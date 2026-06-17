pipeline{
	agent any
	tools{
		maven 'Maven'
	}
	stages{
		stage('Checkout'){
			steps{
				git branch: 'master',
				url: 'https://github.com/SNEHALSJUVEKAR/Mavu.git'
			}
		}
		stage('Build'){
			steps{
				sh 'mvn clean package'
			}
		}
		stage('Test'){
			steps{
				sh 'mvn test'
			}
		}
		stage('Run Application'){
			steps{
				sh 'java -jar target/Mavu-1.0-SNAPSHOT.jar'
			}
		}
	}
	post{
		success{
			echo 'build successful'
		}
		failure{
			echo 'build failure'
		}
	}
}
