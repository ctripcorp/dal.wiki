# 简介

 对于需要事物支持的包含复杂逻辑的数据库操作，可以包装在DalCommand接口里，然后调用DalClient接口提供的支持事物的方法
 
DalClient的execute方法使用事务来处理传入的DalCommand。用户需要实现DalCommand接口，并且将需要放在一个事务里面 的逻辑包含在里面。
同时还支持传入DalCommand list来实现事务逻辑的合理划分和聚合。list中的所有DalCommand都将处于同一个事务里面

# Transaction的提交和回滚

如果在单个command的执行中没有任何的exception出现，则会自动提交修改。否则回滚。对支持command list的处理也是一样，任何一个command出现excpetion，之前执行的command连同当前的都会回滚。否则全部提交。

## Transaction提交和回滚的回调监听器
从版本1.6.0开始支持事务的回调

支持在Transaction提交和回滚的时候自动执行用户注册的监听器

    public interface DalTransactionListener {
        void beforeCommit() throws SQLException;
        void beforeRollback();
        void afterCommit();
        void afterRollback();
    }

## Commit示例

    @Test
    public void testCommitListeners() {
        final DalHints hints = new DalHints();
        final DalTransactionListener testListener = new DalTransactionListener(){
            @Override
            public void beforeCommit() throws SQLException {
                Assert.assertTrue(DalTransactionManager.isInTransaction());
                DalClient c = DalClientFactory.getClient(DalTransactionManager.getLogicDbName());
                c.query("SELECT 1", new StatementParameters(), new DalHints(), new DalResultSetExtractor<Object>() {
                    @Override
                    public Object extract(ResultSet rs) throws SQLException {
                        return null;
                    }
                });
            }
            @Override
            public void beforeRollback() {
                fail();
            }
            @Override
            public void afterCommit() {
                Assert.assertFalse(DalTransactionManager.isInTransaction());
            }
            @Override
            public void afterRollback() {
                fail();
            }            
        };
        
        final DalTransactionListener testListener1 = new DalTransactionListener(){
            @Override
            public void beforeCommit() throws SQLException {
                Assert.assertTrue(DalTransactionManager.isInTransaction());
                DalCommand cmd = new DalCommand() {
                    @Override
                    public boolean execute(DalClient client) throws SQLException {
                        client.query("SELECT 1", new StatementParameters(), new DalHints(), new DalResultSetExtractor<Object>() {
                            @Override
                            public Object extract(ResultSet rs) throws SQLException {
                                return null;
                            }
                        });
                        return false;
                    }
                };
                
                DalClientFactory.getClient(DalTransactionManager.getLogicDbName()).execute(cmd, new DalHints());
            }
            @Override
            public void beforeRollback() {
                fail();
            }
            @Override
            public void afterCommit() {
                Assert.assertFalse(DalTransactionManager.isInTransaction());
            }
            @Override
            public void afterRollback() {
                fail();
            }            
        };
        
        try {
            final DalTransactionManager test = new DalTransactionManager(getDalConnectionManager());
            ConnectionAction<?> action = new ConnectionAction<Object>() {
                public Object execute() throws Exception {
                    DalTransactionManager.register(testListener);
                    DalTransactionManager.register(testListener1);
                    return null;
                }
            };
            action.operation = DalEventEnum.EXECUTE;
            test.doInTransaction(action, hints);
        } catch (Exception e) {
            e.printStackTrace();
            fail();
        }
    }
    
## Rollback示例

    
    @Test
    public void testRollbackListeners() {
        final DalHints hints = new DalHints();
        final DalTransactionListener testListener = new DalTransactionListener(){
            @Override
            public void beforeCommit() {
            }
            @Override
            public void beforeRollback() {
                Assert.assertTrue(DalTransactionManager.isInTransaction());
            }
            @Override
            public void afterCommit() {
                fail();
            }
            @Override
            public void afterRollback() {
                Assert.assertFalse(DalTransactionManager.isInTransaction());
            }            
        };
        
        final DalTransactionListener testListener1 = new DalTransactionListener(){
            @Override
            public void beforeCommit() throws SQLException {
                throw new SQLException();
            }
            @Override
            public void beforeRollback() {
                Assert.assertTrue(DalTransactionManager.isInTransaction());
            }
            @Override
            public void afterCommit() {
                fail();
            }
            @Override
            public void afterRollback() {
                Assert.assertFalse(DalTransactionManager.isInTransaction());
            }            
        };
        
        try {
            final DalTransactionManager test = new DalTransactionManager(getDalConnectionManager());
            ConnectionAction<?> action = new ConnectionAction<Object>() {
                public Object execute() throws Exception {
                    DalTransactionManager.register(testListener);
                    // The 2nd listener will cause transaction rollback
                    DalTransactionManager.register(testListener1);
                    return null;
                }
            };
            action.operation = DalEventEnum.EXECUTE;
            test.doInTransaction(action, hints);
            fail();
        } catch (Exception e) {
        }
    }

# Command的使用

每个command会有一个返回值，该值仅仅在调研command list的时候有判读作用。为true则继续调用当前command后面的command。为false则结束提交当前的transaction，并忽略后面的剩余的command。

command里面既可以调用给定的DalClient，也可以调用已经生成的dao中的任意方法，前提是保证访问的是同一个数据库的表。

# 代码示例

例子。单个command直接使用DalClient
 
        DalClient client = DalClientFactory.getClient("dao_test");
        DalCommand command = new DalCommand() {
            @Override
            public boolean execute(DalClient client) throws SQLException {
                String delete = "delete from Person where id > 2000";
                String insert = "insert into Person values(NULL, 'bbb', 100, 'aaaaa', 100, 1, '2012-05-01 10:10:00',1)";
                String update = "update Person set name='abcde' where id > 2000";
                String[] sqls = new String[]{delete, insert, insert, insert, update};
                System.out.println(client.batchUpdate(sqls, hints));
                StatementParameters parameters = new StatementParameters();
                DalHints hints = new DalHints();
                client.update(delete, parameters, hints);
                selectPerson(client);
                return true;
            }
        };
        DalHints hints = new DalHints();
        client.execute(command, hints);
        
多command方式

        DalClient client = DalClientFactory.getClient("dao_test");
        List<DalCommand> cmds = new LinkedList<DalCommand>();
        cmds.add(new DalCommand() {
            @Override
            public boolean execute(DalClient client) throws SQLException {
                String delete = "delete from Person where id > 2000";
                String insert = "insert into Person values(NULL, 'bbb', 100, 'aaaaa', 100, 1, '2012-05-01 10:10:00')";
                String update = "update Person set name='abcde' where id > 2000";
                String[] sqls = new String[]{insert, insert, insert, update};
                System.out.println(client.batchUpdate(sqls, hints));
                StatementParameters parameters = new StatementParameters();
                DalHints hints = new DalHints();
                client.update(delete, parameters, hints);
                selectPerson(client);
                return true;
            }
        });
          
        cmds.add(new DalCommand() {
            @Override
            public boolean execute(DalClient client) throws SQLException {
                selectPerson(client);
                return false; // 返回false，则后面所有的command都不会被执行，当前事物直接commit
            }
        });
        cmds.add(new DalCommand() {
            @Override
            public boolean execute(DalClient client) throws SQLException {
                selectPerson(client);
                return true;
            }
        });
        DalHints hints = new DalHints();
        client.execute(cmds, hints);
        
# 注意

DalCommand的execute方法缺省提供一个DalClient以供使用，但这不意味着该方法里面只能使用DalClient。只要是针对同一个逻辑数据库的操作，execute里面可以调用任意的基于同一个逻辑数据库的DAO。

例如：
        DalClient client = DalClientFactory.getClient(DATA_BASE);
        private CloggingAppGenDao dao = MysqlDaoFactory.getCloggingAppGenDao();
         
        public AppGenDeleteAndInsertDao(){
         
        }
        public void DeleteAndInsert(final CloggingAppGen gen){
            DalCommand command = new DalCommand() {
                @Override
                public boolean execute(DalClient client) throws SQLException {
                    dao.delete(gen);
                    test();
                    dao.insert(gen);
                    return true;
                }
            };
         
            try {
                client.execute(command, hints);
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
        

