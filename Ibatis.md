1 为什么SqlMapClientFactoryBean可以注入SqlMapClient
  Spring中有两种类型的Bean，一种是普通Bean，另一种是工厂Bean，即FactoryBean，这两种Bean都被容器管理，但工厂Bean跟普通Bean不同，其返回的对象不是指定类的一个实例，其返回的是该FactoryBean的getObject方法所返回的对象。

  public class SqlMapClientFactoryBean implements FactoryBean<SqlMapClient>, InitializingBean 

  源码中有实现getObject方法
  public SqlMapClient getObject() {
		return this.sqlMapClient;
	}

2 idea工程一直报找不到xxx.xml文件
  这是因为在idea工程编译不会编译src的xml文件，在target文件夹下没有ibatis对应的xml文件
