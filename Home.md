Welcome to the s2i-shepherd-drupal wiki!

Building using OpenShift

`oc  new-app https://github.com/hughestech/s2i-shepherd-drupal.git` 


`--> Found Docker image f49eec8 (7 months old) from Docker Hub for "ubuntu:xenial-20170119"`

    `* An image stream will be created as "ubuntu:xenial-20170119" that will track the source image`
    `* A Docker build using source code from https://github.com/hughestech/s2i-shepherd-drupal.git will be created`
      `* The resulting image will be pushed to image stream "s2i-shepherd-drupal:latest"`
      `* Every time "ubuntu:xenial-20170119" changes a new build will be triggered`
    `* This image will be deployed in deployment config "s2i-shepherd-drupal"`
    `* Port 80 will be load balanced by service "s2i-shepherd-drupal"`
      `* Other containers can access this service through the hostname "s2i-shepherd-drupal"`
    `* WARNING: Image "ubuntu:xenial-20170119" runs as the 'root' user which may not be permitted by your cluster administrator`

`--> Creating resources ...`
    `imagestream "ubuntu" created`
    `imagestream "s2i-shepherd-drupal" created`
    `buildconfig "s2i-shepherd-drupal" created`
    `deploymentconfig "s2i-shepherd-drupal" created`
    `service "s2i-shepherd-drupal" created`
`--> Success`
    `Build scheduled, use 'oc logs -f bc/s2i-shepherd-drupal' to track its progress.`
    `Run 'oc status' to view your app. `
