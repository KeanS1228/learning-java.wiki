  mybatis，无论你是出入码门的小白，还是业内十多年工作经验的大佬，应该都是再熟悉不过了，但大多数人使用的想必都是被巨人们简化的版本，即springboot配几个参数，pom导入个依赖然后直接写一个interface类型的mapper，最后直接把sql写在xml里，启动springboot就可以直接调用数据库了，使用起来简单方便，深受我们广大码农喜爱。
  但如果我们不懂得内部原理和实现逻辑，就好比玄幻世界中的修仙者手握神兵却无内力斗气支撑，很容易受其所伤，想必大部分的兄弟们在使用的时候都碰到过多多少少的问题，很多莫名奇妙的问题网上查也查不到，时而出现时而正常，搞得我们自己手足无措不知道怎么解决，抓耳挠腮空叹息，我也是深受此害，所以今天与大家一起来分析一下，mybatis到底是怎么用的，为什么我写个mapper，注上注解就能调数据库了。
  ## mybatis-spring 整合原理，手写spring-mybatis
  #### 1. mybatis的使用（demo名称**mybatis-demo1**已上传）
   要想知道如何整合mybatis，首先要搞清楚mybatis单独是怎么使用的
    首先需要准备一个 **mybatis.xml**
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://192.168.60.133:3306/test"/>
                <property name="username" value="root"/>
                <property name="password" value="123456"/>
            </dataSource>
        </environment>
        <!-- 可以配置多个环境 -->
    </environments>

    <mappers>
        <!-- 我记着以前这里好像可以配置包名或者路径的，但是不知道为什么现在配上去报错找不到mapper，如果不配置这个的话需要在代码中获取到 sqlSession 调用 addMapper(Class mappterInterface) 方法单独添加，或者获取到 configuration 调用 addMappers(String basePackages) 去添加整个包下的 mapper，不然会报错-->
         <mapper class="org.shitj.mapper.TestMapper"/>
    </mappers>
</configuration>
```
  导入 mybatis 的依赖，这里使用的是 gradle（自然是maven熟悉一些，但是既然要学习，就要多尝试没用过的东西，多练习）

**build.gradle:**
```
plugins {
    id 'java'
}

group = 'org.shitj'
version = '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

dependencies {
    testImplementation platform('org.junit:junit-bom:5.10.0')
    testImplementation 'org.junit.jupiter:junit-jupiter'
    // https://mvnrepository.com/artifact/org.mybatis/mybatis
    implementation group: 'org.mybatis', name: 'mybatis', version: '3.5.6'
    // https://mvnrepository.com/artifact/com.alibaba/druid
    implementation group: 'com.alibaba', name: 'druid', version: '1.2.8'
    // https://mvnrepository.com/artifact/com.mysql/mysql-connector-j
    implementation group: 'com.mysql', name: 'mysql-connector-j', version: '8.0.33'
}

test {
    useJUnitPlatform()
}
```
然后我们创建一个 mapper
**TestMapper.java**
```
package org.shitj.mapper;

import org.apache.ibatis.annotations.Select;

public interface TestMapper {

    @Select("select 'test'")
    String selectById();

}

```
最后在 **Main.java** 中调用
```
package org.shitj;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import org.shitj.mapper.TestMapper;

import java.io.IOException;
import java.io.InputStream;

public class Main {
    public static void main(String[] args) throws IOException {
        InputStream in = Resources.getResourceAsStream("mybatis.xml");
        SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(in);
        SqlSession sqlSession = sqlSessionFactory.openSession();
        // 这里因为在 mybatis.xml 里配了，所以可以不写
//        sqlSessionFactory.getConfiguration().addMapper(TestMapper.class);
        TestMapper testMapper = sqlSession.getMapper(TestMapper.class);
        System.out.println(testMapper.selectById());
    }
}
```
输出结果
```
18:15:46: Executing ':Main.main()'...

Starting Gradle Daemon...
Gradle Daemon started in 615 ms
> Task :compileJava UP-TO-DATE
> Task :processResources UP-TO-DATE
> Task :classes UP-TO-DATE
Connected to the target VM, address: 'localhost:64073', transport: 'socket'
Disconnected from the target VM, address: 'localhost:64073', transport: 'socket'

> Task :Main.main()
test

BUILD SUCCESSFUL in 2s
3 actionable tasks: 1 executed, 2 up-to-date
18:15:49: Execution finished ':Main.main()'.
```
我们来大体总结一下，用一个 mybatis.xml 来配置数据源等信息，然后根据 mybatis.xml 的内容生成 SqlSessionFactory，然后获取到 SqlSession 调用 getMapper 获取到代理的 mapper 对象
#### 2. 实现 mapper 注册到 spring 容器
整合 mybatis 到 spring 的本质是将 mybatis 的 mapper 注册成为 spring 容器的 bean，那么如何将 interface 注册成为 bean 呢，肯定是不能使用 @Component 注解的，这里就要提到 Spring 提供的 FactoryBean 这一接口，当我们从 spring 去获取 FactoryBean 时，实际获取到的不是 FactoryBean 这个类的对象，而是调用 getObject 方法获取到的对象，所以我们可以把 mybatis 代理 mapper 的过程放到 getObject 方法中去

新建一个 **KeanFactoryBean.java**
```
package org.shitj.bean;

import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.shitj.mapper.UserMapper;
import org.springframework.beans.factory.FactoryBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class KeanFactoryBean implements FactoryBean<UserMapper> {

    private SqlSession sqlSession;

    @Autowired
    public void setSqlSession(SqlSessionFactory sqlSessionFactory) {
        this.sqlSession = sqlSessionFactory.openSession();
    }

    @Override
    public UserMapper getObject() throws Exception {
        this.sqlSession.getConfiguration().addMapper(UserMapper.class);
        return this.sqlSession.getMapper(UserMapper.class);
    }

    @Override
    public Class<?> getObjectType() {
        return UserMapper.class;
    }
}
```
如此 factoryBean 就准备好了
接下来准备一个 **AppConfig.java** 用于指定扫描包路径以及将 SqlSessionFactory 注册到 Spring 容器
```
package org.shitj.config;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

import java.io.IOException;
import java.io.InputStream;

@Configuration
@ComponentScan("org.shitj")
public class AppConfig {

    @Bean
    public SqlSessionFactory sqlSessionFactory() throws IOException {
        InputStream in = Resources.getResourceAsStream("mybatis.xml");
        SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(in);
        return factory;
    }

}
```
准备业务代码 **UserMapper.java** **UserService.java**
```
package org.shitj.mapper;

import org.apache.ibatis.annotations.Select;

public interface UserMapper {

    @Select("select 'user'")
    String selectById();

}

```
```
package org.shitj.service;

import org.shitj.mapper.UserMapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    @Autowired
    UserMapper userMapper;

    public String selectById() {
        return userMapper.selectById();
    }

}

```
最后我们通过 main 方法去调用
**Main.java**
```
package org.shitj;

import org.shitj.config.AppConfig;
import org.shitj.service.UserService;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
        UserService userService = context.getBean("userService", UserService.class);
        System.out.println(userService.selectById());
    }
}
```
输出结果
```
18:55:21: Executing ':Main.main()'...

Starting Gradle Daemon...
Gradle Daemon started in 538 ms
> Task :compileJava UP-TO-DATE
> Task :processResources UP-TO-DATE
> Task :classes UP-TO-DATE
Connected to the target VM, address: 'localhost:64456', transport: 'socket'
Disconnected from the target VM, address: 'localhost:64456', transport: 'socket'

> Task :Main.main()
user

BUILD SUCCESSFUL in 2s
3 actionable tasks: 1 executed, 2 up-to-date
18:55:24: Execution finished ':Main.main()'.
```
#### 3. 手写 mybatis-spring 简易版
  通过以上demo我们已经完成了初步的整合验证，但实际情况下肯定不可能每写一个 mapper 就去写一个对应的 FactoryBean，我们需要的是每写一个 mapper，都能自动的注入到 Spring 容器中，那么要怎么做到呢，我们可以把上述需求拆分成几个小问题，一是要能获取到所有的mapper，而是把所有获取到的 mapper 都使用 FactoryBean 的方式注册到容器
  首先问题二我们可以将 **KeanFactoryBean** 进行一个通用的改造
```
package org.shitj.bean;

import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.shitj.mapper.UserMapper;
import org.springframework.beans.factory.FactoryBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

//@Component
public class KeanFactoryBean<T> implements FactoryBean<T> {

    private SqlSession sqlSession;

    private Class<T> mapperInterface;

    public KeanFactoryBean(Class<T> mapperInterface) {
        this.mapperInterface = mapperInterface;
    }

    @Autowired
    public void setSqlSession(SqlSessionFactory sqlSessionFactory) {
        this.sqlSession = sqlSessionFactory.openSession();
    }

    @Override
    public T getObject() throws Exception {
        this.sqlSession.getConfiguration().addMapper(this.mapperInterface);
        return this.sqlSession.getMapper(this.mapperInterface);
    }

    @Override
    public Class<T> getObjectType() {
        return this.mapperInterface;
    }
}
```
这么一来，只要在创建 KeanFactoryBean 对象的时候将 mapper 的类型从构造方法的参数传进去就可以适配任何 mapper 了
接下来要解决问题一，要把 java 类扫描并注册到 Spring 容器中，其实 Spring 已经给我们提供了现成的扫描类了--------**ClassPathBeanDefinitionScanner**，但是这个 Scanner 对扫描的类是否能注册成为 BeanDefinition 是有判断标准的，我们来看一下
```
protected boolean isCandidateComponent(MetadataReader metadataReader) throws IOException {
  for (TypeFilter tf : this.excludeFilters) {
    if (tf.match(metadataReader, getMetadataReaderFactory())) {
      return false;
    }
  }
  // 符合includeFilters的会进行条件匹配，通过了才是Bean，也就是先看有没有@Component，再看是否符合@Conditional
  for (TypeFilter tf : this.includeFilters) {
    if (tf.match(metadataReader, getMetadataReaderFactory())) {
      return isConditionMatch(metadataReader);
    }
  }
  return false;
}
```
所有在 excludeFilters 中（也就是 @ComponentScan 里配置在 excludeFilters 的类）都会被排除掉，不在 excludeFilters 里会进行下一个判断，includeFilters（也就是标注 @Component 注解）的类会被通过
```
protected boolean isCandidateComponent(AnnotatedBeanDefinition beanDefinition) {
  AnnotationMetadata metadata = beanDefinition.getMetadata();
  return (metadata.isIndependent() && (metadata.isConcrete() || (metadata.isAbstract() && metadata.hasAnnotatedMethods(Lookup.class.getName()))));
}
```
内部类、不包含 Lookup 注解的抽象类等会被直接排除掉
了解了判断规则，我们也就知道要如何去复写这个 **ClassPathBeanDefinitionScanner** 了
```
package org.shitj.config;

import org.shitj.bean.KeanFactoryBean;
import org.springframework.beans.factory.annotation.AnnotatedBeanDefinition;
import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.beans.factory.config.BeanDefinitionHolder;
import org.springframework.beans.factory.support.BeanDefinitionRegistry;
import org.springframework.context.annotation.ClassPathBeanDefinitionScanner;
import org.springframework.core.type.classreading.MetadataReader;

import java.io.IOException;
import java.util.Set;

public class KeanClassPathBeanDefinitionScanner extends ClassPathBeanDefinitionScanner {

	public KeanClassPathBeanDefinitionScanner(BeanDefinitionRegistry registry) {
		super(registry);
	}

	@Override
	protected boolean isCandidateComponent(MetadataReader metadataReader) throws IOException {
		return metadataReader.getAnnotationMetadata().isInterface();
	}

	@Override
	protected boolean isCandidateComponent(AnnotatedBeanDefinition beanDefinition) {
		return beanDefinition.getMetadata().isInterface();
	}

	@Override
	protected Set<BeanDefinitionHolder> doScan(String... basePackages) {
		Set<BeanDefinitionHolder> beanDefinitionHolders = super.doScan(basePackages);
		for(BeanDefinitionHolder beanDefinitionHolder : beanDefinitionHolders) {
			BeanDefinition beanDefinition = beanDefinitionHolder.getBeanDefinition();
			beanDefinition.getConstructorArgumentValues().addGenericArgumentValue(beanDefinition.getBeanClassName());
			beanDefinition.setBeanClassName(KeanFactoryBean.class.getName());
		}
		return beanDefinitionHolders;
	}
}

```









