mybatis相关依赖包
		`<dependency>`
			`<groupId>org.mybatis</groupId>`
			`<artifactId>mybatis-spring</artifactId>`
		`</dependency>`
		`<dependency>`
			`<groupId>com.alibaba</groupId>`
			`<artifactId>druid</artifactId>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.mybatis</groupId>`
			`<artifactId>mybatis</artifactId>`
		`</dependency>`
		`<dependency>`
			`<groupId>mysql</groupId>`
			`<artifactId>mysql-connector-java</artifactId>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.springframework</groupId>`
			`<artifactId>spring-jdbc</artifactId>`
		`</dependency>`
spring的配置文件

    <!-- MyBatis配置 -->
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource"/>
        <property name="typeAliasesPackage" value="com.revolution.pojo"/>
        <property name="mapperLocations" value="classpath*:mybatis/*.xml"/>
    </bean>
    <!-- 扫描basePackage下所有以@Repository标识的 接口-->
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <property name="basePackage" value="com.revolution.dao,com.revolution.mapper"/>
        <property name="annotationClass" value="org.springframework.stereotype.Repository"/>
    </bean>



## 注解方式

	@Insert("insert into account(id,email) values(null,#{email})")
	public void insert(Account account);

	@Select("select id,email from account ")
	public List<Account> selectList();

	@Select("select id,email from account where id=#{id}")
	public Account selectOne(Long id);

        //like的必须转移，直接写的话记得有bug
        @Select("select id,email from account where email like  like \"%\"${email}\"%\"")
	public Account selectLike(String email);

	@Delete("delete from account where id=#{id}")
	public void delete(Long id);

	@Delete("update  account  set email=#{email} where id=#{id}")
	public void update(Account account);

## 配置文件
暂时不会弄效果。请参考项目中的account_sql.xml的文件
