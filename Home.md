Welcome to the ScrumLords wiki!

To get started with the weather forecast app, you'll need to run all the backend servers first, followed by creating pubsub topics and subscriptions using Google Pubsub emulator, and finally the frontend.

For starters, you'll need to open **7 tabs** in your terminal, first 5 of which should be cd'd to each of the backend services: _manager, session_manager, weather_data_retrieval, model_execution_ and _post_processing_. The remaining two tabs should both be cd'd into manager service: one will be responsible for running the pubsub emulator, with the other one running the pubsub setup script that creates the topics and subscriptions.

Each of the 7 tabs above need to opened in a [conda](https://docs.anaconda.com/anaconda/install/) environment (**highly suggest**) and/or a virtual environment ([virtualenv](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)) called **manager**. Once the environment is created, activate it using: 

`conda activate manager`

In the first tab, after activating the environment, run this **one-time command**: 

`pip install -r requirements-dev.txt` 

This will make sure all required python packages are installed and ready to use.

The next step would be to start each server. In each of the _first 4_ tabs, depending on your OS and shell type, run **either of these commands**:

`zsh runserver.sh`

`bash runserver.sh`

`./runserver.sh`

`sudo ./runserver.sh`

For the 5th tab, i.e. the post_processing service, assuming that your machine has [java](https://www.oracle.com/technetwork/java/javase/downloads/index.html) installed, run the following command to start the server:

`./mvnw spring-boot:run`

If you've reached till this step, you're doing great! You're more than halfway there.

The next step is to turn on the pubsub emulator and create the topics and subscriptions. For that, you need to have _gcloud_ (Google Cloud SDK) installed on your machine. Most likely you won't have that pre-installed, so instructions on how to do that are given [here](https://cloud.google.com/sdk/install). Once you have _gcloud_ up and running, you'll need to run the following command to start the local [emulator](https://cloud.google.com/pubsub/docs/emulator) in the **7th tab**:

`gcloud beta emulators pubsub start`

The above command should start running the _emulator_ on port 8085. Next step is to run **either of the following** commands in the **6th tab**, again depending on your OS and shell type:

`zsh pubsub_setup.sh`

`bash pubsub_setup.sh`

`./pubsub_setup.sh`

`sudo ./pubsub_setup.sh`

That's it! The backend is ready to roll. 

For frontend...