Welcome to the jujuBundles wiki!
to deploy use $ juju deploy ./bundle.yaml
to deploy on existing machines $ juju deploy ./bundle.yaml --map-machines=existing,0=42,1=43,2=44,3=46
to simulate a deploy use $ juju deploy ./bundle.yaml --dry-run --map-machines=existing,0=42,1=43,2=44,3=46
to debug:
   install $ sudo snap install charm
   execute in the folder $ charm proof

