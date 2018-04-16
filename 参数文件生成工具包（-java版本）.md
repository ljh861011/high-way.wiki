# 使用方法
     1.将charm-tool-param-file-0.0.1.jar和generateParaFiles.ini加到classpath下；
     2.将cvicse-jdao-1.0.3.jar、cvicse-msg-1.0.1.jar、xcom-commons-3.0.5.jar加到classpath下；
     3.根据项目实际需求配置generateParaFiles.ini文件；
     4.调用com.charm.tool.param.file.ParamFile类的静态方法generateParaFiles生成参数文件；支持版本号为整形或日期类型；