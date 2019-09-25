## Preparation

* Have Go environment for development
* Install dudenetes:

```bash
go get -v github.com/DATA-DOG/godog/cmd/godog
go get -v github.com/joho/godotenv
go get -v github.com/drpaneas/dudenetes
```

* Install validator:

```bash
git clone https://gitlab.suse.de/mkravec/scripts
cd scripts
```

## Run the validator tests inside dudenetes

### validator.feature
Create this file and copy-paste the following:

```gherkin
Feature: Validator

    Validator is a collection of bash-scripts that deploy a cluster in all supported architectures
    and run a group of e2e tests. These tests are used by QA for the validation of the product
    hence the name validator.

    The tests assume you have cloned the gitlab repository of validator at the current working directory

    Scenario: Create a single master cluster in vmware
        Given there is no cluster_XXX folder at the current directory
        When you run the join test "bash validator_caasp -p vmware -t join -k" for vmware
        Then a folder cluster_XXX must be created

    Scenario: Run basic tests
        When there is cluster_XXX folder
        Then test helm
        And test remove
        And test mixed tests
        And test containers
        And test cilium
        And test psp
        And test auth
        And test reboot
```

#### validator_test.go
Create this file and copy paste the following:

```go
package main

import (
	"fmt"
	"strings"

	"github.com/drpaneas/dudenetes/pkg/run"
	"github.com/drpaneas/dudenetes/pkg/skuba"

	"github.com/DATA-DOG/godog"
)

var clusterXXX string

func thereIsNoClusterXXXFolderAtTheCurrentDirectory() error {
	cmd := "ls | grep cluster_"
	output, err := run.CmdWithPipes(cmd)
	if err != nil {
		return nil
	}
	return run.LogError(cmd, output, err)
}

func youRunTheJoinTestForVmware(arg1 string) error {
	arg1 = skuba.ReplaceVarsWithEnvs(arg1)
	output, err := run.SlowCmd(arg1, 2400)
	if err != nil {
		return run.LogError(arg1, output, err)
	}
	return nil
}

func aFolderClusterXXXMustBeCreated() error {
	cmd := "ls | grep cluster_"
	output, err := run.CmdWithPipes(cmd)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

// Feature 2

func thereIsClusterXXXFolder() error {
	cmd := "ls | grep cluster_"
	output, err := run.CmdWithPipes(cmd)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	clusterXXX = strings.TrimSuffix(output, "\n")
	return nil
}

func testHelm() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t helm -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testRemove() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t skuba_remove -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testMixedTests() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t mixed -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testContainers() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t containers -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testCilium() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t cilium -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testPsp() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t psp -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testAuth() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t auth -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func testReboot() error {
	cmd := fmt.Sprintf("%s %s %s", "bash validator_caasp -j", clusterXXX, "-t reboot -k")
	output, err := run.SlowCmd(cmd, 2400)
	if err != nil {
		return run.LogError(cmd, output, err)
	}
	return nil
}

func FeatureContext(s *godog.Suite) {
	s.Step(`^there is no cluster_XXX folder at the current directory$`, thereIsNoClusterXXXFolderAtTheCurrentDirectory)
	s.Step(`^you run the join test "([^"]*)" for vmware$`, youRunTheJoinTestForVmware)
	s.Step(`^a folder cluster_XXX must be created$`, aFolderClusterXXXMustBeCreated)

	// Feature 2
	s.Step(`^there is cluster_XXX folder$`, thereIsClusterXXXFolder)
	s.Step(`^test helm$`, testHelm)
	s.Step(`^test remove$`, testRemove)
	s.Step(`^test mixed tests$`, testMixedTests)
	s.Step(`^test containers$`, testContainers)
	s.Step(`^test cilium$`, testCilium)
	s.Step(`^test psp$`, testPsp)
	s.Step(`^test auth$`, testAuth)
	s.Step(`^test reboot$`, testReboot)
}
```


#### Execute the tests

```bash
dudenetes test -f validator.feature 
```

_NOTE_: Do not forget to destroy the cluster afterwards: `./validator_caasp -R`. This runs `terraform destroy` basically.

Screenshot: https://i.imgur.com/3HO2tJB.png

![](https://i.imgur.com/3HO2tJB.png)