# CMP9133 - Workshop 1


#### <div align="center">    University of Lincoln

School of Engineering and Physical Sciences

CMP9133 – Programming Principles</div>


## Task1: Create a Github Account

In case you don't have a GitHub account, you can create one at this [link](https://github.com/signup). 
You **MUST** use always the same GitHub account when solving the assessments for this module, since we will keep a list of tuples `<student_id, student_name, student_surname, github_id>` and we allow submission only from one account per student.

Having said so, please fill this [form](https://forms.office.com/e/wGuGDguCpA) before continuing with the tutorial 😀

## Task2: Setup coding environment

  1. Access the Workshop environment at the following [link](https://classroom.github.com/a/Dnz33AXJ).
     You will be greeted by the following message, and you need to accept the assignment.
![371562189-6ab82a3b-df2a-4853-bb63-e576572d5a3d](https://github.com/user-attachments/assets/941e79cd-030f-461c-bfad-e98071749874)

  2. After having accepted the new assignment, please open your development environment by clicking on the black button ("Open in GitHub Codespaces")) 
![371562073-de6ddcc9-4937-4187-8816-b279160c6b9f](https://github.com/user-attachments/assets/ade4eb90-8af3-4ff6-a3a8-135a40498145)

  3. After some loading time, an instance of Visual Studio Code should be visible within your browser, similarly to what you can see in the following image
       ![371562276-a244cb7a-a6c2-4be6-96c3-02e89790feb1](https://github.com/user-attachments/assets/134c66d2-16c3-4c23-92e3-1c6caba584b9)

  4. (Optional) If you are already familiar with VS Code and you have linked it to your GitHub account previously, you may log in to synchronise your own settings and extension.

## Task3: Hello, World!

As the first task for this module, you need to implement a very simple script that outputs in the console the string `Hello, World!`

**Instructions:**

  1. To do so, please modify the function `getHelloWorld()` in the file `hello_world.cpp`.
  2. Open the terminal from the `View -> Terminal` menu
  3. Compile the file project by typing `make` and pressing `Enter` on your keyboard. If the compilation succeded, a new file called `a.out` should appear among the list of files in the project
     
![371562556-075dd303-78dd-4075-bee9-45f548266e3e](https://github.com/user-attachments/assets/73d658a0-2936-4d13-a951-a06b3f7c1f22)

  5. Run the executable by typing in console `./a.out`
     In case your solution passed the test, you should obtain something like the following:
![371562587-a162ae34-6aad-4269-831c-cadb0feb3dba](https://github.com/user-attachments/assets/33407d56-8a5f-410f-b0f2-b5e48c563e1b)

     Differently, if your implementation is not acceptable, you may get something like the following
![371562627-fa9ae426-2be7-42dc-8746-aa8259e41d3c](https://github.com/user-attachments/assets/a442f254-464d-4bcb-8977-edbbd422bd4f)

     Carefully inspecting the console may suggest how the implementation must look to pass the test.
     Similarly, you can also check the `hello_world_test.cpp` file to better understand what output the tests expect.

## Task 4: Submit your solution

  1. When you are happy with your solution, it's now time to submit it online for being graded. You may see on the left an icon looking like a tree with a badge on it. Clicking on it will open a side menu for performing version control on our project:

       ![371562685-b1ad85be-a16f-403b-a6b5-1fd6072d4a1a](https://github.com/user-attachments/assets/9d9c63cd-dd4b-4b0e-bb96-6a1aa1066a9b)

  3. At this point, we want to `commit` the modification we made to the file `hello_world.cpp`. As such, click on the `+` symbol appearing when you hover with your mouse on this file. By doing so, we will add the `hello_world.cpp` file to the list of files staged for commit:

![371562714-ab621c71-c91b-4e9b-8040-84dcf409ad44](https://github.com/user-attachments/assets/57f8570e-80f5-4b1c-80f3-00b6806595a0)
  4. We now need to specify a message for our commit. It must be anything informative about what we have done. You can simply type "Solution" in the text box and then press the green button. You should see now some files need to be synchronised between our project and the remote:

![371562714-ab621c71-c91b-4e9b-8040-84dcf409ad44](https://github.com/user-attachments/assets/12d245e8-0870-49aa-b36d-ee5ccecf7a43)

  5. Now press on the small arrow pointed up to push your changes to the cloud and submit your solution.

![371562803-5fafba00-1187-4ff2-9b2b-b7838e66333e](https://github.com/user-attachments/assets/db2be096-08d4-4342-9eb8-50cea3527d3b)

  6. You can now check on the Workshop page if you passed the test run in the cloud and graded. You should get an image similar to the following one, with a green tick or a red cross next to your submission depending if you passed the test or not. You can click on it to see more details.

![371562832-49d0a35c-e6aa-400b-986c-a64c9f7902ae](https://github.com/user-attachments/assets/0bbf32e5-6c4f-4c0d-af8b-e8a179c1b678)

## NOTE

The test files are protected, meaning that if you try to modify them to pass the test, this will be notified to us visually, with a label next to your submission. As a result, even in the case you successfully pass the test, we will consider you didn't make any submissions and you will incur a score of `0` for this specific workshop.
![371562859-514becf1-7da2-4a08-b386-4388621d52ed](https://github.com/user-attachments/assets/58e74887-6ed5-42d9-991a-8e40f37d4ff8)




