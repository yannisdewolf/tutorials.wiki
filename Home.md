Welcome to the tutorials wiki!

# Gradle
## Tasks

* task2 moet runnen direct na task 1

>    task1.finalizedBy task2 

* closure doLast

>     task task1 {
>          // dit wordt bij setup van task1 uitgevoerd
>          doLast {
>              //dit wordt bij execute van task1 uitgevoerd
>          }
>     }

## gradle daemon

* via command line

>    gradle --daemon clean build

* via property in .gradle/ in home directory

>    gradle.properties
>    org.gradle.daemon=true

* environment variable

>    gradle_opts met -D option