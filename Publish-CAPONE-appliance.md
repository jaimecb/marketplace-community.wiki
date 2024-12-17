## Build image

1. Clone marketplace-community repository
    ```shell
    git clone --recurse-submodules git@github.com:OpenNebula/marketplace-community.git
    cd marketplace-community/apps-code/community-apps
    ```
2. Build CAPONE image
    ```shell
    sudo make -C ../one-apps ubuntu2204
    sudo make capone131
    mv export/capone131.qcow2 export/capone-6.10.0-1-$(date +%Y%m%d).qcow2
    ```

## Release the image to S3

1. Push CAPONE image
    ```shell
    s3cmd put -P export/capone-6.10.0-1-$(date +%Y%m%d).qcow2 s3://opennebula-marketplace/
    ```

2. Set ACL to public
    ```shell
    s3cmd setacl --acl-public s3://opennebula-marketplace/capone-6.10.0-1-$(date +%Y%m%d).qcow2
    ```


Finally, the devops team has to prepare marketplace yamls with the official images and test them.
Once testing is complete, the PRs are handed over to the Infrastructure team to proceed with the publication.
