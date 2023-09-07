# Get the code
In Visual Studio Code, connect to the [summer2023 repo](https://github.com/umgc/summer2023/tree/development) and run a get latest.

Once the code in your local, you may find you need to run `flutter pub get` to install/update any dependencies.

# Set up the .env file
You will also need to populate the `.env` file
There is a like that `.env.release` file is in the `/backend_test_utility`
Rename this `.env.release` to just `.env`
Copy those contents over to `/talker_mobile_app/.env` file

Follow the summer2023 [instructions](https://github.com/umgc/summer2023/blob/development/README.md) on getting an OpenAI key.

Use `flutter run` to build and run the application for a `device sdk gphone64 x86 64`.