# Get the code
In Visual Studio Code, connect to the [summer2023 repo](https://github.com/umgc/summer2023/tree/development) and run a get latest.

Once the code in your local, you may find you need to run `flutter pub get` to install/update any dependencies.

# Set up the .env file
In the folder `cogniopenapp` create a file named `.env`.
Paste the line `OPEN_AI_API_KEY=YOUR-KEY` and replace the text YOUR-KEY with your OpenAI API key.
**DO NOT** share your API key publicly or upload it to source control such as Git.

Follow the summer2023 [instructions](https://github.com/umgc/summer2023/blob/development/README.md) on getting an OpenAI key.

There is a like that `.env.release` file is in the `/backend_test_utility`
Rename this `.env.release` to just `.env`
Copy those contents over to `/talker_mobile_app/.env` file

Follow the summer2023 [instructions](https://github.com/umgc/summer2023/blob/development/README.md) on getting an OpenAI key.

# Build and run the code in debug mode

Use `flutter run` to build and run the application for a `device sdk gphone64 x86 64`.
Once it has compiled (may take 10 mins), the app will be available for testing in the VM.


![image](https://github.com/umgc/fall2023/assets/142551031/2d3c1d99-89c7-41f4-8114-f68f5e3f8e2c)

# Enable mic on emulator
Click on the 3 consecutive dots located on the right of the device.

On the popup Extended Controls window, click on the Microphone tab on the left.

Toggle 'Virtual microphone uses host audio input' to enable.
