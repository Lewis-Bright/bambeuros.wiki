1. Clone the repo.
2. Go to root directory and run ./mvnw spring-boot:run (or use your own mvn command if you have path variable set up)
3. Go to bambeuro-ui and run "npm start"
4. Navigate to localhost:8080/login to begin application (just localhost:8080 will redirect here as well
5. Create two users (remember the names). Login as one and you should be able to see current balance 
6. New transaction is broken through the ui, instead post a request to localhost:8080/users/{id}/transaction with body:
{
"recipient":"${user_name}"
"value":"${value}"
}
replacing ${user_name} and ${value}
