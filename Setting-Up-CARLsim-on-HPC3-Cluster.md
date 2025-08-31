# Account log in
## 1. Recieving a Free HPC3 Account
You must have a **valid UCInetID** to get an account.
1. Send an email to [hpc-support@uci.edu](mailto:hpc-support%40uci.edu) using your UCInent email account with the following information:
* Your name
* Your UCInetID 
* (Optional) If working with a PI contact them to see what resources are available and include the ones you are requesting (make sure to cc the pi in the email)
2. The email opens a ticket in their ticketing system. Once your account is created you will be notified by email.

<img width="1026" height="809" alt="Screenshot 2025-08-31 at 1 50 12 PM" src="https://github.com/user-attachments/assets/65cc3ff7-f070-45c2-90f4-dbc4188ef66d" />

## 2. Logging in
You must use SSH to log in. You can use your terminal of choice and either be connected to a UC Irvine campus network or the [UCI campus VPN](https://www.oit.uci.edu/help/vpn)
1. Log in using ssh:
`$ ssh exampleNETid@hpc3.rcic.uci.edu`
2. It will ask you to fill your UCI net ID password
3. It will ask for the DUO two factor authentication and you will be prompted to enter your options for authentication (in our example we can only do 1)

`Enter a passcode or select one of the following options:`
` 1. Duo Push to XXX-XXX-8301`
`Passcode or option (1-1): `

4. Approve your log in using the DUO app on mobile
5. After so you should be successfully logged in and see the following in your terminal:

'[exampleNETid@login:~] $`

For more log in options and details check this [guide](https://rcic.uci.edu/account/login.html#login).
# CARLsim Set Up
To successfully run CARLsim you must set up the following in your hpc3 environment:
1. CMake: 3.22
2. Google Test: 1.11

## 1. Check CMake
Run the following to ensure that the CMake is the right version:

`$ cmake --version`

If it is not follow the kitmare [site](https://cmake.org/download/) to download the right version, and then scp it to your hpc3 cluster using 
the following command:

`$ scp /path/to/your/local/cmake.tar remote_username@hpc3.rcic.uci.edu:/path/to/remote/directory`

Then execute the following commands to install cmake:

`$ tar -xf cmake-*.tar.gz`

`$ cd cmake-*`

`$ ./bootstrap --prefix=$HOME/local/cmake  # Or any other preferred location in your home directory`

`$ make`

`$ make install`

`$ echo 'export PATH="$HOME/local/cmake/bin:$PATH"' >> ~/.bashrc  # Or ~/.zshrc`

`$ source ~/.bashrc  # Or source ~/.zshrc`

Validate the download using the following command:

`$ cmake --version`

`cmake version 3.26.5`
## 2. Setup Google Test

Clone the latest most stable version of google tests:

`cd ~/git`

`git clone https://github.com/google/googletest.git`

`cd googletest`

`mkdir .build`

`cd .build`

`cmake -DCMAKE_INSTALL_PREFIX=/path/to/user/local/gtest  -DBUILD_SHARED_LIBS=1  -DGTEST_HAS_PTHREAD=1  -DBUILD_GMOCK=OFF ../.`

`make -j4`

`make install`

## 3. Build and Install CARLsim6

Run the following:

`$ git clone https://github.com/UCI-CARL/CARLsim6.git CARLsim6`

`$ cd CARLsim6`

`$ mkdir .build`

`cd .build`

`$cmake   -DCMAKE_INSTALL_PREFIX=/path/to/user/local/carlsim6   -DCARLSIM_NO_CUDA=ON   -DCMAKE_BUILD_TYPE=Release   -DGTest_DIR=/path/to/user/local/gtest/lib64/cmake/GTest   ../.`

`make -j4`

`make install`

# Testing

Run the following to test your code

`cd ~/path/to/CARLsim6/.build/carlsim/test`
`./carlsim-tests`

You should see these results:

<img width="486" height="51" alt="Screenshot 2025-08-31 at 3 48 48 PM" src="https://github.com/user-attachments/assets/f495332f-abf1-4037-9b13-255468c4668c" />

# Setting up VS Code Environment

If you want to work on Visual Studio Code instead of a terminal environment you would need to install the Remote - SSH library:

<img width="714" height="440" alt="Screenshot 2025-08-31 at 3 54 17 PM" src="https://github.com/user-attachments/assets/069a4508-d1ee-41a3-bcee-07d669d809dd" />

Once installed open a new window of VS Code and under the start click Connect To

<img width="600" height="376" alt="Screenshot 2025-08-31 at 3 56 33 PM" src="https://github.com/user-attachments/assets/a6c3f7af-8061-4df9-a6b7-767cd146f9eb" />

Once selected it will cause a pop up on the top search bar where you must click on the Connect To Host...

<img width="719" height="343" alt="Screenshot 2025-08-31 at 3 59 46 PM" src="https://github.com/user-attachments/assets/e7b0435a-eb40-475f-be8d-a73eb5554acc" />

Now you will enter your hpc3 host account (exampleNETid@hpc3.rcic.uci.edu and follow the same steps outlined in the log in section with your password and the DUO verification

Once logged in you will now need to click on the file icon then the open file button and enter your working directory

<img width="600" height="399" alt="Screenshot 2025-08-31 at 4 06 39 PM" src="https://github.com/user-attachments/assets/f7e95c60-05fa-4b22-adf9-55843afa17e3" />

Now you will be able to use Visual Studio to work on your HPC3 directories

<img width="601" height="401" alt="Screenshot 2025-08-31 at 4 06 53 PM" src="https://github.com/user-attachments/assets/db81611f-4650-415a-9ee7-de388ff4b88a" />
