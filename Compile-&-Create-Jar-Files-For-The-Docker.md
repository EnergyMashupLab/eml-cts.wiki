# Compile project - Create Jar files

## Step 1: Importing project from from git
1. Clone project from git: `git clone https://github.com/EnergyMashupLab/eml-cts.git`
   ![git clone](pictures/docker-jar/git%20clone.PNG)
2. Checkout origin/dev-docker branch: `git checkout dev-docker`
   ![git checkout](pictures/docker-jar/git checkout.PNG)

## Step 2: Launch the project in Spring tool
1. Open project in spring tool
   ![springtool_launch](pictures/docker-jar/spring_tool_launch.PNG)
2. Import project -- Go to: `File` -> `Import` -> `Maven` -> `Existing Maven Projects` -> `Finish`
   
   ![maven](pictures/docker-jar/import_maven.PNG)
   ![maven2](pictures/docker-jar/import_maven2.PNG)
   
## Step 3: Run Configuration to create jar files
1. Open Run configurations: `Run` -> `Run Configurations` -> `Maven Build`
2. Make 3 new configurations to run jar files:
    * **Eml-cts** use command- `clean install -Peml-cts`
      ![eml-cts](pictures/docker-jar/eml-cts-jar.PNG)
    * **Lma** use command- `clean install -Plma`
      ![lma](pictures/docker-jar/lma-jar.PNG)
    * **Teua** use command- `clean install -Pteua`
      ![teua](pictures/docker-jar/teua-jar.PNG)
3. Run one command at a time and copy generated jar files to any directory outside `target` directory.
   ![jar directory](pictures/docker-jar/jar-folder.PNG)

    **Note**: Running **Step 2** again will remove previously generated Jar file from target directory.

