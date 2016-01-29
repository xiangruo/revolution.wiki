1. 1．新建src.main.portable．并创建dev.xml/test.xml/prod.xml
1. 2.在pom文件里面加入portable-config-maven-plugin插件
1. ３.编写脚本　mvn clean install -Ptest -Dmaven.test.skip=true
