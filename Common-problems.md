There are both manuals and FAQs for R on the [CRAN website](https://cran.r-project.org/index.html) for all issues not described here.

### Error during package install
If you receive the error: "Error in install.packages : cannot open file ..." there can be several solutions: 
* You may have an antivirus program that is blocking R from accessing files or folders. This can be resolved by adding the folders that R is trying to access (often the library in your R folder) as an exception to the antivirus program. Also adding the commands 'rsession.exe' and 'R.exe' as exceptions could resolve this.
* You may have installed R or RStudio with Administrator rights. Running RStudio as an Administrator may resolve the error.
* Depending on what rights you have on the computer you are using (this can depend on whether you work on a university computer or a personal computer, for example) you may be trying to install packages in folder you don't have access to. You can specifiy where packages should be installed and loaded from in this case.
    ```
    install.packages('package_name', lib="C:/Users/YourName/myRlib")
    library(package_name, lib.loc="C:/Users/YourName/myRlib")
    ```
* For more information see section 4.2 in the [R for Windows FAQ](https://cran.r-project.org/bin/windows/base/rw-FAQ.html)



