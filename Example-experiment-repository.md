[Step 1: Create a GitHub account](#step-1-create-a-github-account)

[Step 2: Create a repository](#step-2-create-a-repository)

[Step 3: Work with collaborators](#step-3-work-with-collaborators)

[Step 4: Create a project](#step-4-create-a-project)

[Step 5: Publish as a website](#step-5-publish-as-a-website)

[Step 6: Saving participant data](#step-6-saving-participant-data)


![](https://media.giphy.com/media/5jYt43Rzz83SeKR4oU/giphy)


# Step 1: Create a GitHub account

1. [Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

2. [Create an account](https://github.com/join)

3. Join the lab organization(s)

4. Create + use personal access token
> a. Create token: Account Settings -> Developer Settings -> Personal Access Token -> Generate new token)

> b. Copy token 

> c. On commandline, configure user settings (add in github username and email):
> ```
> git config --global user.name "<username>"
> git config --global user.email "<email>"
> ```

> e. Set to save git password:
> ```
> git config --global credential.helper cache
> ```

> f. Use token as password when first push to a repo (i.e. when asks for username and password). User info will now be saved and won't need to be reused in the future.


# Step 2: Create a repository

A repository is essentially a folder to hold all the files for a project and track changes.

1. Click Repositories > New

2. Choose a name and write a description.

3. Link it to a local folder on your computer.

```
echo "Example of an experiment repo" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/mwoodb/github_tutorial.git
git push -u origin main
```


## 2A: Clone an existing repository

1. Copy repository link on github (Code -> under HTTPS)
2. On terminal in the folder you want to clone to:

```
git clone <link to repo>
```

4. Edit your task code and push changes.


```
git add .
git commit -m "descriptive message here"
git push origin <branch name>
```


# Step 3: Work with collaborators

1. Invite collaborators to repository.

2. Create a branch for yourself.

> A branch is where you can work on a copy of the code that might not be ready to be in the main version. 

![](https://guides.github.com/activities/hello-world/branching.png)

To make a new branch:

```
git checkout -b <new-branch>
```

Or to move to an existing one:

```
git fetch --all
git checkout <branch-name>
```


3. Open a pull request.

> To propose your changes and incorporate them into a different branch (e.g. main), you can make a *pull request*. After the request is made you or a collaborator can review the changes and *merge* them into the other branch.


# Step 4: Create a project

A project is a way to track issues or milestones.

![](https://github.com/mwoodb/github_tutorial/blob/main/github-project-screenshot.png)

1. Name the project and choose a template

> This will create a board that organizes issues and tasks. 
>
> For example, you can have columns like *To Do* and *In progess* that track whether specific issues have been resolved.
> This can be automated so that when you close an issue it is automatically transferred from *To Do* to *Done*.

2. Create new issues.

> Issues can be anything from bugs to new features that need to be added. These can be assigned to specific projects, milestones, and people.

3. Create milestones.

> Milestones are another way to track progress on a project. For example, when developing a task there could be separate milestones for different versions or different stages of data collection.


# Step 5: Publish as a website

1. Go to repository Settings > Pages

2. Choose a branch and folder as the source (e.g. *main* branch, root (/) folder). Make sure there is an *index.html* file here which will be the main page.

3. Check the site link provided.


# Step 6: Saving participant data

## Repository for saved data
Already setup for both macklab and BuddingMindsLab organizations (*savejs*).

1. Create **private** repository for storing data.
2. Create folder within repository for data files (*/data*).
3. Write a serverless function to receive data from experiments and save it to the *data* folder.
>  Function receives POST requests from verified experiments (allowed sources specified by 'Access-Control-Allow-Origin')
>
>  Parses data sent from the experiment
>
>  Connect to *savejs* repository via GitHub token
>
>  Makes a commit to the *data* folder, saving the participant's data as a new file

> For more help: <br>
> [Netlify Serverless Functions documentation](https://docs.netlify.com/functions/build-with-javascript/)<br>
> [Tutorial on writing Netlify serverless functions](https://itnext.io/how-to-build-and-deploy-serverless-functions-to-netlify-d37418f6f7be)

## Netlify site for hosting serverless function
1. Create new Netlify site
> Link to github repository (savejs) <br>
2. Change site name (e.g. savejs.netlify.app)
3. Add github token as environment variable (Site settings > Build & deploy > environment).
> Token can be generated by going to Github account Settings > Developer settings > Personal access tokens, and creating new token with 'repo' access.<br>
> ``GITHUB TOKEN: <github personal access token>``
4. Deploy Netlify site (built when push to savejs repository or click Deploy > Trigger Deploy on Netlify site page)

## Send data from experiment site
1. At end of jsPsych experiment, organize data into an object. The object must include an `{"experiment": <name>}` field specifying the folder within */data* the file should be saved in.
2. Create new XMLHttpRequest
> Open POST to netlify site (e.g. "https://savejs.netlify.app/.netlify/functions/savejs") <br>
3. Set header information
4. Check connection
5. Send POST request

e.g. 
```
var xhr = new XMLHttpRequest(); 
xhr.open('POST','https://savejs.netlify.app/.netlify/functions/savejs');
xhr.setRequestHeader('Content-Type','application/json');
xhr.onload = function(){
    if(xhr.status==200){
         var response=JSON.parse(xhr.responseText);
         console.log(response.success);
    } 
    else { 
         console.log("failed to send data");
    } 
};
xhr.send(JSON.stringify(data)); 
console.log("success sending data");
```

