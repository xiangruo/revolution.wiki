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
> <insert id="insert" parameterType="Account" keyProperty="id" useGeneratedKeys="true">
> 	<![CDATA[
> 		insert INTO account (id,email) VALUES(null,#{email})
> 	]]>
> </insert>

> </mapper>
