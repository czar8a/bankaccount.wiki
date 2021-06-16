I'm attaching the challenge code. I told to Andres that I'm not too well versed in frontEnd development. For that reason, I made the backEnd API for this challenge.

I wrote the backEnd using spring-boot 2.5.0 and JDK 11, Eclipse IDE for Enterprise Java and Web Developers - 2021-03 was used to write the code. 

I'm attaching a postMan project whit full request examples.

Application is configured to run whit an H2 memory database, scripts that create Shema and populate initial data are in resource/data folder into the project.

Automated testing is part of the project.

![imagen](https://user-images.githubusercontent.com/13644119/122290014-f256a100-ceb8-11eb-9e80-4a39094128ac.png)

I designed a model to support multi-tenant financial company, I didn't use surrogates key, I preferred to use a natural key to identify registers into DB. I added an additional Transaction table, to save credit and debit movements on the account, a resource to check this data was added to.

![imagen](https://user-images.githubusercontent.com/13644119/122290287-334eb580-ceb9-11eb-904d-d6065291d860.png)


Use of the external API api.exchangeratesapi.io is optimized to call only when is necessary, to save requests and money because is a paid API.

When the project is running swagger documentation API could be review in the URL: http://localhost:8585/swagger-ui.html#/

![imagen](https://user-images.githubusercontent.com/13644119/122290488-6729db00-ceb9-11eb-9508-f5431f119d92.png)

![imagen](https://user-images.githubusercontent.com/13644119/122290565-7f99f580-ceb9-11eb-8ead-115209a5fc28.png)

JDK 11
https://download.java.net/java/GA/jdk11/9/GPL/openjdk-11.0.2_windows-x64_bin.zip 

swagger-ui 
http://localhost:8585/swagger-ui.html#/

![imagen](https://user-images.githubusercontent.com/13644119/122290685-9dfff100-ceb9-11eb-8c7f-2a0872dddb47.png)


