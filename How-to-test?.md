Welcome

This is a SOAP service that consumes the pokemon REST API with different methods.

Steps to consume the services.

1. Clone the repository: git clone https://github.com/Adrian190896/bankaya-pokemon.git

   <img width="455" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/4d6e4b7e-aa7e-4612-93e1-05c0d8f4c7f7">

2. Change to master branch: git checkout master 

   <img width="455" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/ee20e686-a625-4957-9624-b6bed18a0e47">

3. Import the project in Springboot (you need to have jdk17 installed in your computer)

   <img width="428" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/66b08c82-8e3c-4245-9534-78c1aff4fb94">

4. Open the terminal and run the commands in the root project: 
* mvn clean install

   <img width="1253" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/d6536e99-5a40-488d-8d08-6bb2effaf959">

5. Update the project 

   <img width="1259" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/0c247b0b-2f1b-4e75-89d6-9bb688a323f0">
   

   <img width="421" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/eeb4b920-cac2-4e12-bf1e-2e3c82cfdbd2">

6. Run the spring boot app

   <img width="901" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/96e29640-2a51-4237-93a6-19299bfc05c8">


7. Open the next url in your favorite explorer: http://localhost:8080/ws/pokemonBankaya.wsdl and if you see the wsdl the project works 
   
   <img width="1227" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/8d3c73d0-eb21-4e1c-a5e4-48fe6692dac4">

8. Test the diferent services with the Postman collection, you can find in src/main/resources/Bankaya pokemon.postman_collection

   [Bankaya pokemon.postman_collection.json](https://github.com/Adrian190896/bankaya-pokemon/files/15257339/Bankaya.pokemon.postman_collection.json)

   <img width="880" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/495bb06d-0fbe-47bd-9c90-cc1e687d7e96">

9. If you have SoapUI open it and click on SOAP, write the project name and in initial WSDL paste http://localhost:8080/ws/pokemonBankaya.wsdl and click on OK

  ![SoapUI](https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/705ad904-c3e1-4058-97ff-43584966a454)

10. Test the services 
 
   <img width="1257" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/34a03b29-5481-4500-b43f-49114d573a21">
  
11. Open the h2 console go to http://localhost:8080/h2-console and make sure you have the following configuration, the Password is password and click on Connect 

    <img width="559" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/0b1d8966-6108-4ebb-8af4-5e35af712919">

12. Click on the table and then click the green execute button and you can see the request logs.

   <img width="692" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/b026c6f6-2658-48e6-9d5a-fea9521267ac">



or

If you have docker after the step 2, you can open the terminal in the project root and run the docker file with the next commands:
* docker build -t pokemon_bankaya .
* docker run -d -p 8080:8080 --name pokemon_bankaya pokemon_bankaya

  <img width="1255" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/5232859f-4297-4b7f-9a43-849f0e42a006">

And then go to step 7



