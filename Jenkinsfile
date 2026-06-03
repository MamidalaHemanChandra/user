@Library('jenkins-shared-library') _

def configMap = [
    project  : "roboshop",
    component: "user"
]

if (env.BRANCH_NAME != 'main') {
    echo "Not main branch, continuing pipeline..."
    nodeJS(configMap)
} else {
    echo "Main branch detected, stopping pipeline..."
    currentBuild.result = 'ABORTED'
    error("Pipeline stopped because branch is main")
}