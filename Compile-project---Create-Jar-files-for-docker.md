# Compile project - Create Jar files

## Step 1: Importing project from from git
1. Clone project from git: `git clone https://github.com/EnergyMashupLab/eml-cts.git`
2. Checkout origin/dev-docker branch: `git checkout dev-docker`

## Step 2: Launch the project in Spring tool
1. Open project in spring tool
2. Import project -- Go to: `File` -> `Import` -> `Maven` -> `Existing Maven Projects` -> `Finish`

## Step 3: Run Configuration to create jar files
1. Open Run configurations: `Run` -> `Run Configurations` -> `Maven Build` 
2. Make 3 new configurations to run jar files:
    * **Eml-cts** use command- `clean install -Peml-cts`
    * **Lma** use command- `clean install -Plma`
    * **Teua** use command- `clean install -Pteua`
3. Run one command at a time and copy generated jar files to any directory outside `target` directory.

    **PN**: Next command will remove previously generated Jar file from target directory.

