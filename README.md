## PROJECT GOALS ##
The goal of this project is very simple. It serves as a simplistic, understandable, much faster port of the CWU-VKD-LAB MOEKA project. We continue on this task of creating hansel chains and reducing the number of questions asked to an expert by using the properties of monotonicity. We explore new question ordering techniques, and new ways of reducing our final Disjunctive Normal Form function to reduce complexity to an SME.

## REQUIREMENTS ##
- **Java 21** - This project requires Java 21 or higher
- **Maven** - Modern maven for building and running
- **Graphviz** - For generating visualizations

### Java 21 Setup

Check if you have Java 21 installed:
```bash
java -version
```

If you don't have Java 21, install it:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install openjdk-21-jdk

# Fedora/RHEL
sudo dnf install java-21-openjdk-devel

# macOS (using Homebrew)
brew install openjdk@21
```

### Setting JAVA_HOME (Required for Gradle)

If you get a "Cannot find a Java installation" error, you need to set `JAVA_HOME`:

**Linux/macOS:**
```bash
# Find your Java installation path
readlink -f $(which java)
# This will show something like: /usr/lib/jvm/java-21-openjdk-amd64/bin/java

# Set JAVA_HOME permanently (use the path WITHOUT /bin/java)
echo 'export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Verify it's set
echo $JAVA_HOME
```

**For zsh users**, replace `~/.bashrc` with `~/.zshrc`

### Installing Graphviz

```bash
# Ubuntu/Debian
sudo apt install graphviz

# Fedora/RHEL
sudo dnf install graphviz

# macOS
brew install graphviz
```

## RUNNING ##
- Requires modern maven to run so install maven for your system (package manager/ installer).
- To run the program, simply `./run.sh`. You may need to give it the old `chmod +x run.sh`.
- Alternatively you can run `mvn clean compile`, to compile, and `mvn exec:java` to run. 
- Running in debug gives you more logging, and more info in the pictures as well. To do this './run.sh debug'
- To view logs, 'cat debug' after a run
- You will need `graphviz` installed on your machine. This [link] (https://enterprise-architecture.org/university/graphviz-install/) may be useful, or you can ask AI to give you the CLI command to install.

## MACHINE LEARNING INTERVIEWS:
- You will need to find a dataset which behaves monotonically. As a pre processing step, if the class labels are not already 0, 1, ...N, you will need to ctrl f and replace. For example if it is healthy, possibly cancer, definitely cancer, you would replace "healthy" with 0.
- If an attribute behaves BACKWARDS, meaning that the value increasing is a bad thing, you will need to invert the meaning and values. For example if a 0 is the best, 10 being the worst, you would need to replace the values with 10 - <attribute value> for that attribute. This is so that we are always having attributes with values higher, lead to an increasing score.

## TODO:
- allow viz to load before or during interview (refactor to make use of interactive viz)
- add specification of "impossible attribute combinations to interactive interview setup"
- allow LLM to explore datasets (create the prompt) and have it suggest which attributes are dependent on one another to be grouped
- Update WBC with findings of monotonicity violations? 