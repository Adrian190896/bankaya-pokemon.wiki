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
* mvn clean
* mvn clean install

   <img width="1259" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/01b79d97-3592-402a-973e-0b4bc98aaeeb">

5. Update the project 

   <img width="1259" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/0c247b0b-2f1b-4e75-89d6-9bb688a323f0">
   
   <img width="421" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/eeb4b920-cac2-4e12-bf1e-2e3c82cfdbd2">

5. Run the spring boot app

   <img width="901" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/96e29640-2a51-4237-93a6-19299bfc05c8">

6. Open the nexturl in your favorite explorer: http://localhost:8080/ws/pokemonBankaya.wsdl and if you see the wsdl the project works 
   
   <img width="1227" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/8d3c73d0-eb21-4e1c-a5e4-48fe6692dac4">

6. Test the diferent services with the Postman collection, you can find in src/main/resources/Bankaya pokemon.postman_collection

7. If you have a soapUI open it and go to http://localhost:8080/ws/pokemonBankaya.wsdl in the your favorite explorer you must see something like that: 

or

After the step 2 you can open the terminal in the proyect and run the docker file the next commands:
* docker build -t pokemon_bankaya .
* docker run -d -p 8080:8080 --name pokemon_bankaya pokemon_bankaya

  <img width="1255" alt="image" src="https://github.com/Adrian190896/bankaya-pokemon/assets/55713598/5232859f-4297-4b7f-9a43-849f0e42a006">





