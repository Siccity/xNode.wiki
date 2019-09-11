## Introduction
There are countless advantages to using git. 
This tutorial will take you through the process of cloning xNode into your project. 

## 1. Install and setup git-fork
Git-fork is a free and well designed git client for Windows and Mac. While it is possible to use git from command-line I heavily recommend getting a client.

Download and install: https://git-fork.com/

## 2. Get xNode into your project
<details><summary>If your project is already a git repository: Add xNode as a submodule.</summary>
From git-fork, open your project, then right-click *Submodules* on the left panel and hit *Add New Submodule...*

![image](https://user-images.githubusercontent.com/6402525/64680211-a540d200-d47d-11e9-8469-c173216e9df8.png)

In the dialog box that pops up, paste `git@github.com:Siccity/xNode.git` into the URL field, and set the folder to *Assets/Submodules/xNode*.

Note: You can use any other folder as long as it's inside the Assets folder. For example *Assets/xNode* will work fine as well.

![image](https://user-images.githubusercontent.com/6402525/64680600-66f7e280-d47e-11e9-9eee-8e402bf216fb.png)

Once you got that done, hit *Add Submodule* and you're done.
</details>

<details><summary>If you don't have your project backed up by git: Clone xNode. </summary>
From git-fork, click *File/Clone...*

![image](https://user-images.githubusercontent.com/6402525/64680943-11700580-d47f-11e9-84e5-78307811b278.png)

In the dialog box that pops up, paste `git@github.com:Siccity/xNode.git` into the URL field, and set the parent folder to wherever you want xNode to be. For example, setting parent folder to C:/Unity/MyProject/Assets *Assets/Submodules/xNode*.

![image](https://user-images.githubusercontent.com/6402525/64681344-d5897000-d47f-11e9-8e5a-e04f3e063dac.png)
</details>