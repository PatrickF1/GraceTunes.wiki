THE FEATURE REQUIRING TESSERACT HAS BEEN CANCELLED. THIS IS NOT REQUIRED FOR YOUR ENVIRONMENT.

We need to use an older version of tesseract because the gem does not support the latest version, `3.04`.

##On OSX

```
brew install
https://raw.githubusercontent.com/Homebrew/homebrew/8ba134eda537d2cee7daa7ebdd9f728389d9c53e/Library/Formula/tesseract.rb
```
from http://stackoverflow.com/a/33636970

##On Ubuntu
First install the required libraries and tools for compiling.

```
sudo apt-get install libpng-dev libjpeg-dev libtiff-dev zlib1g-dev
sudo apt-get install gcc g++
sudo apt-get install autoconf automake libtool checkinstall
```

Install Leptonica from source. The latest version as of writing is 1.73.
```
wget http://www.leptonica.org/source/leptonica-1.69.tar.gz
tar -zxvf leptonica-1.69.tar.gz
cd leptonica-1.69
./configure
make
sudo checkinstall
sudo ldconfig
```

Then install Tesseract OCR from source.
```
wget https://tesseract-ocr.googlecode.com/files/tesseract-ocr-3.02.02.tar.gz
tar -zxvf tesseract-ocr-3.02.02.tar.gz
cd tesseract-ocr
./autogen.sh
./configure
make (this may take a while)
sudo make install
sudo ldconfig
```
from http://miphol.com/muse/2013/05/install-tesseract-ocr-on-ubunt.html