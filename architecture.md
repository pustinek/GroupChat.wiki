## Multiple server communication
Having two or more servers communicating with each other, the configuration need to be set to MySQL and have redis enabled. 
Redis is used by servers to subscribe to events that happen on other server. For example deleting group, accepting invite and the most important part, sending messages.

![redis_communication image](https://storage.googleapis.com/github_images/GroupChat/redis_communication.png)




