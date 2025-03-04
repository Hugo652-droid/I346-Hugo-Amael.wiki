# Conception de l'infrastructure
## Propriétés de l'infrastructure 
| Element réseau | Machine consernée | Valeur |
|----------------|-------------------|--------|
| Adresse IP VCP | vpc-i346 | 10.0.0.0/16 |
| Region | vpc-i346| eu-central-01 |
| Internet Gateway | vpc-i346 |  |
| Avaliability Zone | Sous-réseau devopsteam05 | eu-central-01-1a |
| Pool d'Adresse IP privée | Sous-réseau devopsteam05 | 10.0.5.0/24 |
| Adresse IP privée | CLI_WIN | 10.0.5.1/24 |
| Adresse IP privée | CLI_LIN | 10.0.5.2/24 |
| Adresse IP publique | EIP-SSH-SRV | 52.59.181.213 |

## Puissance de calcul
| Elements | Machine consernée | Valeur |
|----------------|-------------------|--------|
| Gestion des VM | CLI_WIN | EC2 |
| Gestion des VM| CLI_LIN | EC2  |
| Stockage des VM | CLI_WIN | EBS |
| Stockage des VM | CLI_LIN | EBS |
| Groupe de sécurité | CLI_WIN; CLI_LIN | DEVOPSTEAM05 |
| Image ISO VM | CLI_WIN | AMI |
| Image ISO VM | CLI_LIN | AMI |
| Key pair | CLI_WIN | NON-DEFINI |
| Key pair | CLI_LIN | NON-DEFINI |

## Diagramme de l'infrastructure

![image](https://github.com/user-attachments/assets/b43d2cd6-7cee-4c5d-ad47-b7365032c474)
``` 
cloud-architecture-diagram

// Define groups and nodes
Internet [icon: cloud]

VPC_SI-CMI2b [icon: aws-vpc] {
  IGW [icon: aws-internet-gateway]

  Main Server {
    SSH_SRV [icon: aws-ec2]
    NAT [icon: aws-nat-gateway]
  }

  Route_Table [icon: aws-route-table]

  Subnet_Devopsteam05 [color: red] {
    Cli_WIN [icon: aws-ec2]
    Cli_LIN [icon: aws-ec2]
  }
}


// Define connections
Internet > IGW > SSH_SRV 
SSH_SRV > Route_Table
Route_Table > Cli_WIN, Cli_LIN
Route_Table > NAT > IGW > Internet 
```

