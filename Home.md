Welcome to the Popcoin test wiki. This is a learning coin utilising the Cryptonote coin as a basis.


# Building

To make the required files on windows utilising Visual Studio 14 (2015):

cmake -G "Visual Studio 14 Win64" -DBOOST_ROOT="C:\local\boost_1_61_0" -DBOOST_LIBRARYDIR="C:\local\boost_1_61_0\lib64-msvc-14.0"

# Running

## On Windows

There are many files available in the repository. For the moment we are using the command line to run the various services. Currently we have a VPS server that is running our main node and allows connections in. The IP Address for this server is 54.244.41.183.

First download the binaries from our Mega account or build them. The build instructions are a little poor at the moment but we will re-write them shortly.

To run open a command line by (Win8, Win10) right clicking in the left had corner and choose Command Prompt. On Win7 or WinVista or WinXP (heaven forbid) click start and in the run section type 'cmd' and press enter.

Navigate to where you saved the PopCoin files. I suggest c:\popcoin.

You will notice there are many executable files. The key ones we are interested in at the moment are popcoind.exe and simplecoin.exe. 

First run popcoind.exe --add-nodes 54.244.41.183:21333

This is the main popcoin daemon and will connect to the popcoin network. The node you are adding is our main vps we will setup additional servers as required. Once running minimise the window and leave it.

Open a new command window and goto your popcoin folder once more.

Run simplewallet.exe

It will ask you if you want to create a new wallet file. Do this. Call the file wallet.bin. Once this is done the wallet will connect to the daemon and will allow you to run the various commands.

## To Mine

Considering there are very few miners due to the test nature of this anyone can mine from the wallet and generate coins. Do this by running the following command:

start-mining <number of threads>

<number of threads> is the concurrent number of threads to run when finding coins. Check how many cores your cpu has and use less threads than that number. If you still want to use your PC for other things then choose 1 or 2.

Due to the difficulty calculations the more people who mine the higher the difficulty.