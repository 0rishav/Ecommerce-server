
node {
    stage('Variable Declaration'){
        def appName = 'Ecommerce MultiBranch Pipeline'
        def appVersion = '1.0.0'
        def appPort = 8000
        def isProduction = true

        echo '--- Variable Values ---'

        echo "Application Name: ${appName}"
        echo "Application Version: ${appVersion}"
        echo "Application PORT: ${appPort}"
        echo "Application Environment: ${isProduction}"

        echo '--- Runtime Data Types ---'

        echo "Application Name Type : ${appName.getClass().getSimpleName()}"
        echo "Application Version Type : ${appVersion.getClass().getSimpleName()}"
        echo "Application PORT Type : ${appPort.getClass().getSimpleName()}"
        echo "Application Environment Type : ${isProduction.getClass().getSimpleName()}"

    }

    stage('Variable reassignment'){

        def appVersion = '1.0.0'

        echo "Before Assignment: ${appVersion}"
        echo "Before Type: ${appVersion.getClass().getSimpleName()}"

        appVersion = 1

        echo "After Assignment: ${appVersion}"
        echo "After Type: ${appVersion.getClass().getSimpleName()}"

        appVersion = true

        echo "Final Value: ${appVersion}"
        echo "Final Type: ${appVersion.getClass().getSimpleName()}"

    }
}
