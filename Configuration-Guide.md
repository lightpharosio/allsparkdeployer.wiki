### Hosts

1. Edit the file hosts to fit with your needs, like:
2. Define the ansible_user (In this example we use a account named allspark)

~~~~
[all]
localhost ansible_connection=ssh ansible_user=allspark
~~~~

### Group_vars

1. Edit the file group_vars/all.yml to fit with your needs, like:
2. The allspark_root_domain to use your domain name (each component will be exposed as a subdomain).
3. The allspark_docker_version to choose the docker version you want.
4. Enable or disable component using their enabled boolean toggle.

~~~~
allspark_monitoring:
  enabled: true
~~~~

### HTTPS

In order to provide HTTPS, you can either :

1. Enable self signed certificates by activating the allspark_haproxy.ssl.enabled and allspark_haproxy.ssl.selfsigned.enabled flags.
2. Import a certificate from your control machine : enable allspark_haproxy.ssl.enabled, set the allspark_haproxy.ssl.certificates_directory variable to a folder on the control machine containing PEM certificates named like their endpoint (e.g: infra.allspark.localhost.pem)

You can also do a mix of both, imported certificates will be picked over generated ones, allowing you to import certificates for some of the endpoints and let Allspark generate the missing ones.

<aside class="notice">
For wildcard and UCC certificates signing multiple domains, simply copy the file (or create a symbolic link pointing to it) to mirror the new endpoint e.g:
</aside>

~~~~
cp infra.allspark.localhost.pem chat.allspark.localhost
~~~~

### Downloads

<aside class="notice">
You can customize the image or tag for a component by overriding the component_image and component_tag, using either :
</aside>

* Ansible extra vars
* Add those variables to your group_vars/all.yml file.
e.g: gitlab

~~~~
   # Change gitlab-ce to gitlab-ee
   gitlab_image: gitlab_ee
   gitlab_tag: latest
~~~~

You can access the complete list of available components in the roles/downloads/defaults/main.yml file.
