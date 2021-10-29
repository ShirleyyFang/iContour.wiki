Frontend: ReactJS? <br>
Backend & Deployment: 

|             Feature           |          Google cloud Platform         | Amazon AWS [example 8:04](https://youtu.be/JgwI22y_eFA)|
| ------------------------------| -------------------------------------- | ------------------------------ |
| 1. Login system: `Authentication`  | Firebase Authentication<br> [example](https://console.firebase.google.com/u/0/project/javacoffee-7f6a9/authentication/users) |  Amazon Cognito |
| 2. Restrict user access to certain cases<br> 3. Save User Progress<br> | Firestore Database<br> [example](https://console.firebase.google.com/u/0/project/javacoffee-7f6a9/firestore/data/~2FUser~2FShKA9VKAb3fCSyBE7K8nEyXuBT32)|DynamoDB |
| 4. Store pictures & videos | Firebase Storage | Bucket |
| 5. Deployment | Firebase Hosting | AWS Amplify |
| - Cost | [Billing example](https://firebase.google.com/docs/firestore/billing-example) | [Billing example](https://www.linkedin.com/pulse/how-much-does-cost-host-websiteapp-aws-cloud-alfonso-valdes/)|

Questions:
1. Since we want to restrict user access to certain cases, then when a new user registered, how does he know which cases he will be assigned to? - randomly assigned? - ask user for additional input? - assigned by us but user has to wait, then how to notify us&them? <br>
2. Save user progress: we only save which pages/chapters the user have completed, do we save any user input (their answers to the questions or contourings)? <br>
- For Leith part, the user will select the answer which will lead them to a branch of questions - so we will need to save their selection. <br>
3. Where do we put the contouring algorithm? 


