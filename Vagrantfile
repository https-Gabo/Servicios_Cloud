Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64" # Ubuntu 22.04 LTS

  # Configuración de red
  config.vm.network "forwarded_port", guest: 5173, host: 5173 # Frontend
  config.vm.network "forwarded_port", guest: 3001, host: 3001 # API
  config.vm.network "forwarded_port", guest: 27017, host: 27017 # MongoDB

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "4096"
    vb.cpus = 2
    vb.name = "signbridge-isolated-env"
  end

  # Instalación automática de Docker y Docker Compose
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y ca-certificates curl gnupg lsb-release
    mkdir -p /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
    apt-get update
    apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
    usermod -aG docker vagrant
    
    # Instalar Docker Compose (versión standalone para compatibilidad)
    curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    chmod +x /usr/local/bin/docker-compose
  SHELL

  config.vm.post_up_message = "Entorno virtualizado listo. Entra con 'vagrant ssh' y ejecuta 'docker-compose up' dentro de /vagrant"
end
