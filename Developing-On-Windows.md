If you are on Windows and have WSL installed, follow [Installing From Source](Installing-From-Source).

**If you do not have WSL installed, follow these instructions:**

* Download and install [git for Windows](https://git-scm.com/download/win). The exact version does not matter.

* Download the Elixir for Windows webinstaller [from here](https://github.com/elixir-lang/elixir-windows-setup/releases/download/v2.1/elixir-websetup.exe)

* Run the installer, and choose the version of Elixir listed in the `.tool-versions` file in the main repository.

Once everything has been installed, open a command prompt and make sure you can run these commands.

**Note that the specific versions may be different than are listed here. The important thing is that they match what is in your `.tool-versions` file.**

```
C:\>git --version
git version 2.30.0.windows.2

C:\>elixir --version
Erlang/OTP 21 [erts-10.3] [64-bit] [smp:12:12] [ds:12:12:10] [async-threads:1]

Elixir 1.11.3 (compiled with Erlang/OTP 21)

```

If any of the commands are not found, you will need to follow the instructions for the various projects to add them to the system `$PATH`.

Continue on from the [Build the app](Installing-From-Source#build-the-app-and-run-the-local-development-server) step on the wiki.