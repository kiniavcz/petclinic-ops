def runCommand(String command, boolean returnStatus = false) {
    if (isUnix()) {
        return sh(script: command, returnStatus: returnStatus)
    }
    return bat(script: command, returnStatus: returnStatus)
}

pipeline {
    agent any
    tools {
        jdk 'Java'
    }
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
