# Installation

## Installation of the Application

### Step 1 → Clone the repository
Open a terminal and run the command:

```bash
git clone https://github.com/RominaRodriguez5/Pure-Stream.git
````
### Step 2 → Build the Project

Run the following command to build the project:

```bash
mvn clean package
````
### Step 3 → Run the Application

Use the following command to open the application:

```bash
java -jar target/PureStream.jar
````
## Installation of the Component (Required)

### Option A → Using an IDE

#### Step 1 → Open the project in your IDE (NetBeans / IntelliJ / Eclipse)

- **Application:**  
  https://github.com/RominaRodriguez5/Pure-Stream.git  

- **Component:**  
  https://github.com/RominaRodriguez5/MediaPollingClientComponent.git  
#### Step 2 → Add the Component to the Project
Add `MediaPollingClientComponent.jar` inside the `PureStream` project.

#### Step 3 → Rebuild the Project
Rebuild the project to apply the changes.

---

### Option B → Manual Setup

#### Step 1 → Create the libs Folder
In the application project root, create a folder called: libs/

#### Step 2 → Add the Component
Place `MediaPollingClientComponent.jar` inside the `libs/` folder.

#### Step 3 → Run the Application
Run the application with the component included.

