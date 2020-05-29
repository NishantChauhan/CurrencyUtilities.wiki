## Project Structure

```html
\---CurrencyUtilities
    +---.github                                                          --> CI for develop branch
    |   \---workflows                                                    
    +---.nginx                                                           --> NGINX configuration for Docker image
    +---.vscode                                                          
    +---e2e                                                              --> VS Code specific settings
    |   \---src                                                          
    |       +---page-objects                                             --> Application Page Objects for Protractor
    |       \---sanity                                                   --> Sanity Test Suite for Regression
    |           +---about-page                                           
    |           +---app-page                                           
    |           +---convertor-card                                       
    |           \---home-page                                            
    +---jenkins                                                          --> Jenkins Scripts for Docker deployment
    |   \---scripts                                                      
    \---src                                                             
        +---app                                                          --> App Module
        |   +---about                                                    --> About Page
        |   +---common                                                   --> Common Typescript objects
        |   +---currency-convertor                                       --> Convertor Page Module
        |   |   +---convertor-card                                       --> Convertor Card Page
        |   |   +---currency-card-error                                  --> Error Page
        |   |   +---currency-conversion-result                           --> Result Page
        |   |   \---currency-support-validator                           --> Validation for Currency Support
        |   +---currency-service                                         --> Common Service to communicate with backend
        |   +---home                                                     --> Home Page
        |   +---mock-response                                            --> Mock Responses for Karma Unit Tests
        |   +---page-not-found                                           --> Page Not Found Page
        |   \---under-construction                                       --> Under Construction Page
        +---assets                                                       --> Images, Icons, etc.
        \---environments                                                 --> Environment variables and scripts
```				                                                         