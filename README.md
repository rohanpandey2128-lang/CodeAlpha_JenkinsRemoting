
# CodeAlpha Jenkins Remoting Project

## Project Overview
This project demonstrates Jenkins Remoting by connecting a Windows build agent to a Jenkins controller using WebSocket communication.

## Objectives
- Configure a Jenkins controller and remote agent.
- Establish secure agent connectivity.
- Execute build jobs on a selected agent using labels.
- Verify remote execution through Jenkins Console Output.

## Technologies Used
- Jenkins 2.580.3
- Java OpenJDK 21
- Jenkins Remoting
- Windows 10/11
- WebSocket

## Agent Configuration

| Setting | Value |
|---|---|
| Agent Name | Windows-Agent-01 |
| Remote Root | C:\JenkinsAgent |
| Label | windows-agent |
| Executors | 1 |
| Launch Method | Connect agent to controller |
| Connection | WebSocket |

## Build Execution

Created a Freestyle project named `Remote-Agent-Test`.

The job was restricted to the `windows-agent` label and executed these commands:

```bat
hostname
whoami
java -version
echo Build executed successfully on Jenkins Agent!
```

## Verification

The Jenkins Console Output confirmed:

- Remote execution on Windows-Agent-01.
- Workspace: `C:\JenkinsAgent\workspace\Remote-Agent-Test`
- Java version: OpenJDK 21.0.13.1
- Build result: SUCCESS

## Architecture Note

For this demonstration, the Jenkins controller and agent ran on the same Windows computer as separate Jenkins components. A second physical machine would be required to demonstrate multi-machine distributed execution.

## Security Notes

- Agent authentication uses a Jenkins-generated secret.
- Never publish agent secrets or credentials.
- WebSocket is used for agent communication.
  ## Pipeline Execution

A Jenkins Declarative Pipeline was configured using
Pipeline script from SCM.

The pipeline successfully:
- Checked out the GitHub repository.
- Executed on Windows-Agent-01.
- Displayed hostname, username and Java version.
- Completed both pipeline stages successfully.

Final Status: SUCCESS

## Author
Rohan Pandey

## Internship
CodeAlpha - DevOps Internship
