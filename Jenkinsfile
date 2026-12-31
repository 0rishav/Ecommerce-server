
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

    stage('List Operation'){
        def environments = ["dev", "staging", "prod"]

        echo "All Environments: ${environments}"
        echo "Index 0 : ${environments[0]}"
        echo "Index 1 : ${environments[1]}"
        echo "Index 2 : ${environments[2]}"
        echo "Index -1: ${environments[-1]}"
        echo "Index -2: ${environments[-2]}"

        environments.add("hotfix")

        echo "After add elements : ${environments}"

        environments.remove("staging")

        echo "After removing elements : ${environments}"

        environments[2] = "pre-prod"

        echo "After Updating elements : ${environments}"

        echo "Pre-prod Exists: ${environments.contains('pre-prod')}"

        echo "Size of Lists : ${environments.size()}"

    }
}
