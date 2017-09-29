
private DataTable ToDataTable(IList<People> peopleList , bool insert)
{
    DataTable dt = new DataTable();
    dt.Columns.Add("PeopleID", typeof(long));
    dt.Columns.Add("Name", typeof(string));
    dt.Columns.Add("CityID", typeof(int));
    dt.Columns.Add("ProvinceID", typeof(int));
    dt.Columns.Add("CountryID", typeof(int));
    int i = 0;
    foreach (People peopleInfo in peopleList)
    {
        DataRow row = dt.NewRow();
        row["PeopleID"] = (insert) ? ++i : peopleInfo.PeopleID;

        row["Name"] = peopleInfo.Name;

        row["CityID"] = peopleInfo.CityID;

        row["ProvinceID"] = peopleInfo.ProvinceID;

        row["CountryID"] = peopleInfo.CountryID;

        dt.Rows.Add(row);
    }
    return dt;
}

/// <summary>
///  批量插入People
/// </summary>
/// <param name="people">People实体对象列表</param>
/// <returns>状态代码</returns>
public int BulkInsertPeople(IList<People> peopleList)
{
    try
    {
        DataTable dt = this.ToDataTable(peopleList,true);
        StatementParameterCollection parameters = new StatementParameterCollection();
        parameters.Add(new StatementParameter { Value = dt, Name = "TVP_People", ExtendTypeValue = SqlDbType.Structured, ExtendType = 1 });
        parameters.Add(new StatementParameter { Name = "@return", Direction = ParameterDirection.ReturnValue });
        baseDao.ExecSp("spT_People_i", parameters);
        return (int)parameters["@return"].Value;
        
    }
    catch (Exception ex)
    {
        throw new DalException("调用PeopleDao时，访问BulkInsert时出错", ex);
    }
}
/// <summary>
///  批量修改People
/// </summary>
/// <param name="people">People实体对象列表</param>
/// <returns>状态代码</returns>
public int BulkUpdatePeople(IList<People> peopleList)
{
    try
    {
        DataTable dt = this.ToDataTable(peopleList,false);
        StatementParameterCollection parameters = new StatementParameterCollection();
        parameters.Add(new StatementParameter { Value = dt, Name = "TVP_People", ExtendTypeValue = SqlDbType.Structured, ExtendType = 1 });
        parameters.Add(new StatementParameter { Name = "@return", Direction = ParameterDirection.ReturnValue });
        baseDao.ExecSp("spT_People_u", parameters);
        return (int)parameters["@return"].Value;
        
    }
    catch (Exception ex)
    {
        throw new DalException("调用PeopleDao时，访问BulkUpdate时出错", ex);
    }
}
/// <summary>
///  批量删除People
/// </summary>
/// <param name="people">People实体对象列表</param>
/// <returns>状态代码</returns>
public int BulkDeletePeople(IList<People> peopleList)
{
    try
    {
        DataTable dt = this.ToDataTable(peopleList,false);
        StatementParameterCollection parameters = new StatementParameterCollection();
        parameters.Add(new StatementParameter { Value = dt, Name = "TVP_People", ExtendTypeValue = SqlDbType.Structured, ExtendType = 1 });
        parameters.Add(new StatementParameter { Name = "@return", Direction = ParameterDirection.ReturnValue });
        baseDao.ExecSp("spT_People_d", parameters);
        return (int)parameters["@return"].Value;
        
    }
    catch (Exception ex)
    {
        throw new DalException("调用PeopleDao时，访问BulkDelete时出错", ex);
    }
}

public IList<Person> TestTvpQuery()
{
    BaseDao dao = BaseDaoFactory.CreateBaseDao("UnitTest_SqlServer");
     
    DataTable dt = new DataTable("TVP_Person");
    dt.Columns.Add("ID", typeof(int));
    dt.Columns.Add("Name", typeof(string));
    dt.Columns.Add("Age", typeof(int));
    dt.Columns.Add("Birth", typeof(DateTime));

    var dr = dt.NewRow();
    dr["ID"] = 1000773;
    dt.Rows.Add(dr);

    string sql = "SELECT * FROM Person(NOLOCK) C WHERE ID IN(SELECT ID FROM @TVP_Person)";
    StatementParameterCollection parameters = new StatementParameterCollection();
    parameters.Add(new StatementParameter() { Value = dt, Name = "TVP_Person", ExtendTypeValue = SqlDbType.Structured, ExtendType = 1, TypeName = "TVP_Person" });
    return dao.SelectList<Person>(sql, parameters);
}