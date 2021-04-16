## Destroy elastic server
`salt-cloud -d dev-monitor`

## Build
`salt-cloud -P -m /etc/salt/cloud.maps.d/dev-environment.map -l debug`

## Configure server
`salt 'dev-monitor' state.highstate pillar='{"bootstrap_pass": "<password>"}'`