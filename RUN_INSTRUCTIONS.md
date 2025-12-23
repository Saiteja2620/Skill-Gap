## Skill Gap Platform - Prerequisites to Begin

Before starting this process, ensure you have:
- Python 3.8 or higher installed
- Node.js version 14 or higher and npm (Node Package Manager)
- MongoDB installed and running (the following commands assume you have MongoDB installed and running). 

## Skills Gap Platform – Setting Up and Running the Back-End

Step 1: Navigate to the Backend folder

shell

cd backend

Step 2: Create a new Virtual Environment (if you don't already have one)

python

python3 -m venv venv
python
Step 3: Activate your Virtual Environment

You now need to activate your Virtual Environment. To do this, you will issue one of these commands, depending on your operating system.

If you are using macOS or Linux, type: 

shell

source venv/bin/activate

If you are using Windows, type: 

bash

venv\Scripts\activate


Step 4: Install the required Dependencies

bash

pip install -U pip
pip install -r requirements.txt

Step 5: Starting MongoDB (if it is not already running)

To start MongoDB you can run `brew services start mongodb/brew/mongodb` on macOS if you are using Homebrew. If you installed MongoDB manually, run `mongod --config /opt/mongod.conf`.

Step 6: Start the Back-End Server

To start the Back-End Server, run the following command in your terminal:
bash

uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

You can access the back-end through `http://localhost:8000/`.

You can access the API documentation at `http://localhost:8000/docs`.

Step 7: Seed the Database with Sample Data (Optional – only for the first time set up).

Open a new terminal and run the following command: 

shell

curl -X POST http://localhost:8000/seeddata


## Skill Gap Platform – Setting Up and Running the Front-End

1) Move To The Frontend Directory

shell

cd frontend


2) Install Required Packages (if not already installed)

bash

npm install


3) Start Your Front-End Development Server

shell

npm start


The Frontend Development Server will automatically launch your front end application at `http://localhost:3000`.

## Running Both Back-End and Front-End Together

Option 1: Use the Startup Script

To do this, you will execute one of the commands below using your terminal:

shell
npm run dev
npm run backend
npm run frontend


The above command will start both servers. You can open your browser and navigate to `http://localhost:3000` to view the front-end application running against the back-end application.