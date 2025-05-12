pipeline {
                agent {
                    docker {
                        image 'mouadh07/dbt-custom:1.9'
                        args '-u root -v /var/run/docker.sock:/var/run/docker.sock --network postgres_jenkins'
                    }
                }

                environment {

                     PROJECT_ID = "${params.PROJECT_ID}"
                     MODEL_NAME = "${params.MODEL_NAME}"
                     RUN_ALL = "${params.RUN_ALL}".toBoolean()


                    DBT_PROFILES_DIR = "${WORKSPACE}/dbt_profiles"
                }

                stages {
                    stage('Setup') {
                        steps {
                            checkout scm

                        }
                    }

                    stage('Run dbt') {
                        steps {
                            script {
                                if (env.RUN_ALL.toBoolean()) {
                                    sh 'dbt run'
                                } else {
                                    sh "dbt run --select ${env.MODEL_NAME}"
                                }
                            }
                        }
                    }


                }


            }