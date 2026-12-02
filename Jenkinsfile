pipeline {
	
   agent any
	
   options {
	skipDefaultCheckout(true)
   }

   environment {
	APP_NAME = 'devops-cicd-project'
	ENVIRONMENT = 'development'
   }

  stages {

     stage('Checkout') {
	steps {
	    echo 'checking out application source code'
            checkout scm
         }
     }

     stage('Build') {
	steps {
	    echo 'Starting application build'

	    sh '''
		echo "APPLICATION: $APP_NAME"
		echo "ENVIRONMENT: $ENVIRONMENT"
		echo "Build Number: $BUILD_NUMBER"

		echo "Checking application files..."
		ls -lah

		test -f index.html
		echo "Application files verified"
	   '''
	}
    }

    stage('Test') {
	steps {
	   echo 'Running application validation'

	  sh '''
		grep -q "Welcome to My DevOps Project" index.html
		echo "Application content validation passed"
	  '''
	}
      }
    }
  
    post {
	success {
	    echo 'CI Pipeline completed successfully!'
	}

	failure {
	    echo 'CI Pipeline failed. Check console output'
	}

	always {
	    echo 'Pipeline execution finished.'
	}
    }
}
