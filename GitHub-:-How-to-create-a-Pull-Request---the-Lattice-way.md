Before we begin, what exactly is a Pull Request?

### 🗄️  GitHub Pull Requests
Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

In layman's terms :
You find a repository "Pokemon" on GitHub.
You find out that some details in "Pikachu"(a file in the repository mentioned above) are incorrect.
You decide you want to make changes to this repository by filling in the correct information.
After you make the changes to the file, you want your changes to be merged with the "Pokemon" repository.

Here comes the role of "Pull Requests".
You will need to create a pull request to discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

------

### 😕  Okay, but how do I create a pull request? 
(Explained in a manner even 'you' can create one) 

Follow these steps:
1. Fork the repository (top right corner fork button) you want to contribute to.
2. A new repository will be now be added in your GitHub account with the same name as the one you want to contribute.
3. Congrats you just successfully forked a repository on GitHub.
4. Clone or Pull the forked repository from your account or make any minor changes to the files on GitHub itself.
5. Commit changes and push your code.
6. Now its time to create a pull request.
7. Select pull request and create a new pull request.
8. Add title and message describing your pull request and submit.
9. That's it. Its that simple.
--------
### 😃  Creating Pull Requests for Lattice
Standards to follow while creating pull requests at Lattice.

### 📝  Points to remember :
1. Your pull requests should have a title describing the changes you've made. It makes it easy for the reviewer to get an idea about your pull request. 

    #### 🖊️  How to write a title :
      - If its a new feature add FEATURE or FEAT before your title. Ex. "FEAT : Login UI"
      - If its a fix add FIX  before your title. Ex. "FIX : Login UI"
      - If you're still working on the changes, add [WIP] before your title. Ex. "[WIP] FEAT : Login UI"
      - If your code is related to configurations. Prefix with [BUILD CONFIG]
      - If your code is related to Related to documentation. Prefix with [DOCS] 

2. Explain your pull request in brief, keep it  detailed and to the point.
3. Add screenshots, GIFs, etc for the reviewer's better understanding of your changes.
4. Don't forget to tag the accounts you want a review from. Ex. "@username"
5. Be mindful about the branches you are selecting while creating pull requests.

---------------------------------------------------------------------------------------------------------------------------------------------------

## FAQs and Misc Issues 
### Why is it called 'Pull' Request if I am 'Push'ing my code?
Because its not you its them!
Pull requests are sent to the owner of the repository requesting them to merge your changes with their existing code base by you.
Simply said, its a request (you make) to pull your contributions and merge with their repository.

### DO NOT PULL THE FORKED REPOSITORY INTO YOUR WORKING DIRECTORY ON YOUR LOCAL MACHINE
Create a separate folder on your local machine for the forked repository and make changes there or copy your files there.
Running git pull commands may erase all your working directory files.
Once you have set up the remote and branch, you can work normally with git after your data is in sync with GitHub.


### A YouTube Tutorial (by an 🇮🇳 Indian guy obviously)
<https://www.youtube.com/watch?v=e3bjQX9jIBk> - Git Github Tutorial 10: What is Pull Request?