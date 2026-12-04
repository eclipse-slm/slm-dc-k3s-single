// Molecule runs in the test image of this capability (eclipse-slm/slm#97): the execution environment of capability.json
// plus molecule and the molecule drivers (OpenStack, vSphere, docker), built by .github/workflows/build-execution-environment.yml.
// The playbooks are tested with exactly the ansible-core, collections, roles and Python packages they run with in the SLM.
// Tag builds use <image>:<tag>-molecule, all other builds <image>:main-molecule, i.e. the execution environment of main:
// a change of execution-environment/ on a branch is tested here only after its merge (GitHub Actions builds the image
// of every pull request). The job parameter / environment variable MOLECULE_TEST_IMAGE overrides the image.
def testImageRepository = "ghcr.io/eclipse-slm/ansible-ee-k3s-single"
def testImage = env.MOLECULE_TEST_IMAGE ?: "${testImageRepository}:${env.TAG_NAME ?: 'main'}-molecule"

def default_test_list = [
//  ["title",       "role", "action",   "scenario", "args"],
    ["install",     "setup",  "test",   "install",   "--destroy never --report"],
    ["uninstall",     "setup",  "test",   "uninstall",   "--destroy never --report"]
    // ["deploy",      "use",  "test",     "deploy",   "--destroy never --report"],
    // ["undeploy",    "use",  "test",     "undeploy", "--destroy never --report"],
    // ["uninstall",   "use",  "cleanup",  "deploy",   "--report"]
]

def scenarios = [
    "ubuntu1804":   default_test_list,
    "ubuntu2004":   default_test_list,
    "ubuntu2204":   default_test_list,
    "ubuntu2404":   default_test_list,
    "debian11":     default_test_list,
    "debian12":     default_test_list,
    "debian13":     default_test_list,
    "centos7":      default_test_list,
    "centos8":      default_test_list,
    "centos9":      default_test_list,
    "centos10":     default_test_list
]

parallel_stages = [:]

for (kv in mapToList(scenarios)) {
    def platform = kv[0]
    def testList = kv[1]

    parallel_stages[platform] = {
        docker
            .image(testImage)
            .inside("--name ${JOB_NAME}_${platform} -e OS_AUTH_URL=${OS_AUTH_URL} -e OS_USERNAME=${OS_APPLICATION_CREDENTIAL_ID} -e OS_PASSWORD=${OS_APPLICATION_CREDENTIAL_SECRET} -u root") {

            stage("${platform} - Dependencies") {
                // Only the test-only create/destroy role (root requirements.yml); everything the playbooks need is
                // part of the image. Installed into the roles path of this container.
                sh "ansible-galaxy role install -r requirements.yml"
            }

            try {
                for(int i = 0; i < testList.size(); i++) {
                    def title = testList[i][0]
                    def role = testList[i][1]
                    def action = testList[i][2]
                    def scenario = testList[i][3]
                    def args = testList[i][4]

                    stage("${platform} - ${title}") {
                        sh "cd ./roles/${role} && molecule ${action} -s ${scenario}-${platform} ${args}"
                    }
                }
            } finally {
                def title = "destroy"
                def role = testList[0][1]
                def action = "destroy"
                def scenario = testList[0][3]
                def args = "--report"

                stage("${platform} - ${title}") {
                    sh "cd ./roles/${role} && molecule ${action} -s ${scenario}-${platform} ${args}"
                }
            }
        }
    }
}

node {
    checkout scm

    // inside() does not pull an image that is already present: pull the current :main-molecule
    echo "Test image: ${testImage}"
    docker.image(testImage).pull()

    withCredentials([usernamePassword(
        credentialsId: 'openstack-credentials',
        usernameVariable: 'OS_APPLICATION_CREDENTIAL_ID',
        passwordVariable: 'OS_APPLICATION_CREDENTIAL_SECRET'
    )]) {

        parallel(parallel_stages)

    }
}

@NonCPS
List<List<?>> mapToList(Map map) {
  return map.collect { it ->
    [it.key, it.value]
  }
}