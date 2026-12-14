pipeline{
agent any

environment{
REGISTRY="localhost:5000"
IMAGE_NAME="abh-app"
}

stages{
stage("Checkout")
{
steps{
checkout scm
}
}

stage("Build and test application")
{
steps{
bat '"C:\\Users\\Nuaym Shingeti\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe"'
}
}

stage("Build and tag docker image")
{
steps
{
bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
}
}

stage("Push image to registry")
{
steps
{
bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
}
}
}


post{
success{
echo "Pipeline succeeded ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally"
}
}
}
