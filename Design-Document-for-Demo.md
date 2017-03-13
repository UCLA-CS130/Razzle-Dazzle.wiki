# Hello, Welcome Professors to the Razzle-Dazzle Demo Document!
## Here you shall find instructions to demo our code on your local machine
### We have it deployed on AWS too, but it is easiest to demo some features on your local machine.

## Preface
Please accept our sincere apologies for the messy file setup, We should have had separate folders for our files.

Do run the following on the linux VM. 

Let's begin!

Please clone our repository using the following command

    git clone --recursive http://github.com/UCLA-CS130/Razzle-Dazzle

Now, Once you are in the Razzle-Dazzle directory, you can build our web server using the following commands

    make clean //Clean any previous build
    make //build webserver
    make test //run unit tests on code
    make integration //run integration tests on code
    make coverage //run 


Wow! Congratulations you (hopefully) just built the web server without any compilation issues. Phew!  
If not, Damn, That's embarrassing! Look for the kid's hiding behind their laptops right now. 

Now to test the web server, you can power it up using the following 

    ./webserver deploy_config

This should start our server on http://127.0.0.1:8080





 
