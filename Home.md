# Configurando projeto Spring MVC + Maven para deploy no Heroku

1. Colocar o projeto em um repositório do GitHub
2. Criar uma conta no Heroku e criar um novo app com deployment no GitHub (é bacana configurar deploy automático)
3. Para configurar a versão do Java que iremos usar no Heroku: criar o arquivo `system.properties` no diretório raiz do projeto, cujo conteúdo deve ser somente:

   `java.runtime.version=11`

4. Para configurar o _dynos_ que iremos usar no Heroku: criar o arquivo `Procfile` no diretório raiz do projeto, cujo conteúdo deve ser somente:

   `web: java $JAVA_OPTS -jar target/dependency/webapp-runner.jar --port $PORT target/*.war`

5. Incluir o plugin do Webapp Runner no pom.xml

```
<build>
    ...
    <plugins>
        ...
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals><goal>copy</goal></goals>
                    <configuration>
                        <artifactItems>
                            <artifactItem>
                                <groupId>com.heroku</groupId>
                                <artifactId>webapp-runner</artifactId>
                                <version>9.0.30.0</version>
                                <destFileName>webapp-runner.jar</destFileName>
                            </artifactItem>
                        </artifactItems>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```
