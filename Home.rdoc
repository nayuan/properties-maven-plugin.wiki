# *properties-maven-plugin*
properties-maven-plugin是一个maven插件，致力于提高开发效率，降低配置出错的概率。

# *pom配置方式*
`
<plugins>
	<plugin>
		<groupId>com.dplugin.maven.plugins</groupId>
		<artifactId>properties-maven-plugin</artifactId>
		<version>1.0.0</version>
		<dependencies>
			<dependency>
				<groupId>mysql</groupId>
				<artifactId>mysql-connector-java</artifactId>
				<version>5.1.18</version>
			</dependency>
		</dependencies>
	</plugin>
	......
</plugins>
`