# 简介
DAL采取JMX作为缺省的运行状态的监视和修改机制。通过MBean支持数据库熔断配置和操作。

#
基于JMX的组件包括原有的：

    HA相关的配置和状态
    Markdown相关的配置和状态
    Timeout相关的配置和状态
    DatabaseSet的状态。包括名字，是否markdown和markdown的时间。该组件只支持人工markdown
    Datasource的状态（allinone）。包括名字，是否人工markdown和时间，是否自动markdown和时间

# Markup算法

Dal支持在数据库频繁报告timeout错误时做markdown，并在进入markdown状态以后，过一段时间自动markup。用户可以选择配置自动markup的延迟，缺省的delay是30s。

下面的单元测试代码显示了实际运行过程中从发现错误到markdown，再到markup的过程

    @Before
    public void setUp(){
        DalStatusManager.getMarkdownStatus().setEnableAutoMarkDown(false);
        DalStatusManager.getTimeoutMarkdown().setEnabled(false);
        DalStatusManager.getTimeoutMarkdown().setErrorCountThreshold(5);
        DalStatusManager.getMarkdownStatus().setAutoMarkUpDelay(10);
        MarkdownManager.resetAutoMarkdowns();
    }
     
    @Test
    public void markdownAndDisableAutoMarkdownTest() throws Exception{
        DalStatusManager.getMarkdownStatus().setEnableAutoMarkDown(true);
        DalStatusManager.getTimeoutMarkdown().setEnabled(true);
         
        Assert.assertFalse(MarkdownManager.isMarkdown(dbName));
        for (int i = 0; i < 10; i++) {
            MarkdownManager.detect(this.mockDalConnection(), 1000, this.mockTimeoutException());
        }
        Thread.sleep(1000);
        Assert.assertTrue(DalStatusManager.getMarkdownStatus().isMarkdown(dbName));
         
        // Disable auto markdown
        DalStatusManager.getMarkdownStatus().setEnableAutoMarkDown(false);
        Assert.assertFalse(DalStatusManager.getMarkdownStatus().isMarkdown(dbName));
        //Enable again    
        DalStatusManager.getMarkdownStatus().setEnableAutoMarkDown(true);
        Assert.assertFalse(DalStatusManager.getMarkdownStatus().isMarkdown(dbName));
         
        for (int i = 0; i < 4; i++) {
            MarkdownManager.detect(this.mockDalConnection(), 1000, this.mockTimeoutException());
            Assert.assertFalse(DalStatusManager.getMarkdownStatus().isMarkdown(dbName));
        }
         
        MarkdownManager.detect(this.mockDalConnection(), 1000, this.mockTimeoutException());
        Thread.sleep(1000);
        Assert.assertTrue(DalStatusManager.getMarkdownStatus().isMarkdown(dbName));
    }