To configure a connection to an SSL cluster, open insulator and click on the `Add new cluster` button.

![Cluster list view](Images/ConfigureSSL/ClusterList.png)

A configuration window for the new cluster will open.
Start filling the `Cluster name` field and the `Endpoint (url:port)` as in the figure below. Also, select the `Use SSL (Aiven)` checkbox.

![New cluster view](Images/ConfigureSSL/NewCluster.png)

If you already have a `keystore` and a `truststore` file, you can just select them using
the `Select file` button. Also, the `keystore password` and `truststore password` must be set.

Click `Save` when you are happy with the configurations.

# Configure for Aiven cluster

If you don't have already a keystore and a truststore file (like when an Aiven Kafka cluster is used), you can build them starting from the `Access key`, `Access certificate` and `CA Certificate` that you can download from the Aiven console.

Save the `Access key` in a file called `service.key`, the `Access Certificate` in `service.cert` and the `CA Certificate` in `ca.pem`.
Open a terminal and navigate to the folder cotaining the `pem`s file you saved in the previous steps.

![Aiven kafka service](Images/ConfigureSSL/ServicesAiven.png)

Now run the following:

```bash
openssl pkcs12 -export -inkey service.key -in service.cert -out client.keystore.p12 -name service_key

# When prompted, insert the password for the keystore

keytool -import -file ca.pem -alias CA -keystore client.truststore.jks

# When prompted, insert the password for the truststore and answer yes to `Trust this certificate? [no]:`.
```

Select the earlier create `client.truststore.jks` using the select file button next to the `SSL Truststore Location` and insert the password.

Do the same for the `SSL Keystore Location` using the `client.truststore.jks`. Follow an example of complete configuration.

![New SSL Cluster view](Images/ConfigureSSL/NewSSLCluster.png)

See Aiven documentation for more details at https://help.aiven.io/en/articles/3660348-kafkatool-integration-with-aiven-for-kafka