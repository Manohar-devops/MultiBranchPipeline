pipeline {
    agent any
    parameters {
        string (name: 'CHANGE_TICKET', defaultValue: 'CH12345', description: 'Please enter your change ticket')
        booleanParam (name: 'is SRE Approved ?', defaultValue: true, description: 'is approval taken from SRE ?')
        choice(name: 'Release', choices: 'Regular\nHotfix', description: 'What release is this')
        password(name: 'PASSWORD', defaultValue: '', description: 'Enter the password')

    }
    stages {
        stage ('Deploy to Dev') {
            steps {
                echo "Deploying to Dev is successfull"
            }
        }
        stage ('Deploy to Prod') {
            steps {
                echo "Your change ticket is: ${params.CHANGE_TICKET} is valid"
                echo "Your ticket is: ${params.Release}"
                echo "Password is: ${params.PASSWORD} "
            }
        }
    }
}
