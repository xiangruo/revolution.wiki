### javaee
* 新建src.main.portable．并创建dev.xml/test.xml/prod.xml
* 在pom文件里面加入portable-config-maven-plugin插件
* 编写脚本　mvn clean install -Ptest -Dmaven.test.skip=true
* [请参考revolution项目](https://github.com/xiangruo/revolution/blob/master/revolution-web/pom.xml)
### javase
* maven-assembly-plugin插件
* [请参考revolution-j2se-demo](https://github.com/xiangruo/revolution/tree/master/revolution-j2se-demo)
