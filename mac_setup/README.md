brew install colima docker kubectl k3d
colima start --cpu 4 --memory 4 --disk 20 --vm-type=vz
docker network create --driver bridge k3d-mono-net
k3d cluster create --config k3d_config.yaml
