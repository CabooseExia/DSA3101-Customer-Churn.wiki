# 👨🏻‍💻 Setting up

1. **Create a GitHub Account**:

If you don't already have a GitHub account, you'll need to create one. GitHub is a platform where developers collaborate on projects, share code, and build amazing things together. Go to [GitHub](https://github.com/) and follow the instructions to sign up for an account.

![GitHub](https://drive.google.com/uc?export=download&id=14bw0ch4vZ4W0TaV08rNKrDCRe4VpfLyN)

2. **Install Git**:

Git is a version control system that helps you manage and track changes to your code. Download and install Git from the official website if you haven't done so: 

[Download Git](https://git-scm.com/downloads)

![Git](https://drive.google.com/uc?export=download&id=1czhXRHszHI1sku21kGvQgRGC5P4K1VCj)

During the installation process, you'll be prompted to configure Git. Make sure to enter your name and email address accurately as this information will be associated with your Git commits.

3. **Install Docker Desktop**:

Docker Desktop allows you to build, share, and run containerized applications. Containers are like lightweight virtual machines that package your application and its dependencies, making it easy to deploy and run consistently across different environments.

[Download Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)

[Download Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)

![DockerD](https://drive.google.com/uc?export=download&id=1Pue9pqMj8pyX9r4DyBBdSwjEnq9oHiKY)

4. **Fork the Repository**:

Forking creates a copy of a repository in your GitHub account. This allows you to freely experiment with changes without affecting the original project. Navigate to the `DSA3101-Customer-Churn` repository, click on the 'Fork' button in the top-right corner of the page, and select your GitHub username as the destination.

![Forking](https://drive.google.com/uc?export=download&id=1wBRW2oX6Gcj7RQvR6Dfwy08PENOdTg67)

5. **Clone Your Forked Repository**:

Open a terminal or command prompt on your computer and run the following command, replacing YOUR_GITHUB_USERNAME with your actual GitHub username:

`git clone git@github.com:YOUR_GITHUB_USERNAME/DSA3101-Customer-Churn.git`

This command downloads the project to your computer.

6. **Start Docker Daemon**:

Open the Docker Desktop application and the Docker Daemon would automatically begin running.

![Daemon](https://drive.google.com/uc?export=download&id=1nNm9Bx4M7QUbBl_Sa3owz6XrNipnZcTR)

7. **Navigate to Directory with docker-compose.yml**:

Once the project folder is downloaded to your computer, use the cd command in your terminal or command prompt to navigate to the directory where the docker-compose.yml file is located. This file contains the configuration for the GXSmartChurn project's Docker setup.

`cd path_to_the_project_repo/DSA3101-Customer-Churn`

8. **Run the Docker Compose File**:

Execute the following command to set up the project environment. This command builds images for the frontend and backend services, and then creates and runs containers for them.

`docker-compose up`

9. **Access the Application**:

After the setup process is complete, you'll see a URL where the app is running. Open a web browser and go to http://127.0.0.1:5003/ or http://localhost:5003/ to use the frontend web application. 

![Docker1](https://drive.google.com/uc?export=download&id=1xHY00JYDEw09Kdvome-g08MzEYYSkeGi)

Alternatively, you can open Docker Desktop to see the containers running. Look for the container mapped to port 5003, and click on it to open the application in your web browser.

![Docker2](https://drive.google.com/uc?export=download&id=1afvz-WH7h6WLJfQAumi5vgH3NSRxENO_)

10. **Congratulations!** 

You've successfully set up your project environment. If you have any questions or encounter any issues, feel free to ask for help [here](https://www.reddit.com/r/GXSmartChurn/). Happy coding! 🚀

# 🏖️ Git Repository (Structure)

- Data_Synthesis/
  - data/
  - README.md
  - NEW_DataSynthesis.ipynb
- Docker/
  - API/
    - BackendOutput.ipynb
    - BackendOutput.py
    - Dockerfile
    - Predicted_Data.csv
    - Report_Dict.json
    - requirements.txt
  - Frontend/
    - static/
      - DH.css
      - DH_1.js
      - DH_2.js
      - EA.css
      - EA.js
      - GXSChurn.png
      - KPI.css
      - KPI.js
      - LE.css
      - LE.js
    - templates/
      - DH_1.html
      - DH_2.html
      - EA_1.html
      - EA_2.html
      - KPI.html
      - LE.html
    - .gitattributes
    - .gitignore
    - Dockerfile
    - Predicted_Data.csv
    - README.md
    - Report_Dict.json
    - app.py
    - docker-compose.yaml
    - requirements.txt
  - Models/
    - .ipynb_checkpoints/
    - Customer Churn Prediction.ipynb
    - Customer Churn Prediction.py
    - Dockerfile
    - FeatureDropped.json
    - Model Training.ipynb
    - Model Training.py
    - Models.json
    - Predicted_Data.csv
    - README.md
    - Report_Dict.json
    - requirements.txt
    - test.csv
    - train.csv
- README.md
- docker-compose.yaml