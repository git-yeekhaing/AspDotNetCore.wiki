**LaunchSettings.json file**  
 - is only used within the local development machine.  
 -  this file is not required when we publishing the asp.net core application to the production server.  

**appsettings.json**  
- if you have a configuration setting in multiple configuration sources with the same configuration key, then the later configuration sources will override the earlier configuration sources.  

**What is the Default Orders of reading the configuration sources?**  
1. appsettings.json, 
1. appsettings.{Environment}.json here we use appsettings.development.json
1. User secrets
1. Environment variables
1. Command-line arguments  

