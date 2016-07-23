# *properties-maven-plugin*
properties-maven-plugin是一个maven插件，致力于提高开发效率，降低配置出错的概率。

# *pom配置方式*
`
<plugins>
<plugin>
				<groupId>com.dplugin.maven.plugins</groupId>
				<artifactId>properties-maven-plugin</artifactId>
				<version>1.0.33</version>
				<dependencies>
					<dependency>
						<groupId>mysql</groupId>
						<artifactId>mysql-connector-java</artifactId>
						<version>5.1.18</version>
					</dependency>
				</dependencies>
				<configuration>
					<skip>false</skip>
					<skipReplace>false</skipReplace>
					<skipCreate>false</skipCreate>
					<encoding>UTF-8</encoding>
					<packSeparator>.</packSeparator>
					<packKeySeparator>@</packKeySeparator>
					<isCover>true</isCover>

					<!--<directory>${basedir}/src/main/**/demo.properties</directory>-->
					<dataSource>
						<url>jdbc:mysql://localhost:3306/system?createDatabaseIfNotExist=true&amp;useUnicode=true&amp;characterEncoding=utf-8</url>
						<username>root</username>
						<password></password>

						<rootId></rootId>
						<sqlGetIdByPidAndPack>select id from manager_sys_dict_tree where pid = ? and ename = ?</sqlGetIdByPidAndPack>
						<sqlGetPropertiesByPid>select id, remark title, code `key`, value from manager_sys_dict_values where tid = ?</sqlGetPropertiesByPid>
					</dataSource>

					<replaceRules>
						<rule>
							<filtering>true</filtering>
							<pack>key</pack>
							<includes>
								<include>src/main/**/*.properties</include>
								<include>src/main/**/*.xml</include>
							</includes>
							<excludes>
								<!--<exclude></exclude>-->
							</excludes>
						</rule>
					</replaceRules>
					<createRules>
						<rule>
							<filtering>true</filtering>
							<file>src/main/resources/test.properties</file>
							<includePackes>
								<pack>aa.bb.cc</pack>
								<pack>DICT.SYSTEM.PEOPLE.USERSTATUS</pack>
							</includePackes>
						</rule>
					</createRules>
				</configuration>
			</plugin>

</plugins>
`