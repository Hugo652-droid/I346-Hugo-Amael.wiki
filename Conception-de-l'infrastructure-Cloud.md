# Conception de l'infrastructure
## Propriétés de l'infrastructure 

| Machine concernée | ID | Region | Pool d'IP / IP |
|---|---|---|---|
| vpc-i346 | vpc-0a22d771f16ae549d | eu-central-1 | 10.0.0.0/16 |
| igw-lin3 | igw-059306bf876cf19f6 | - | - |
| subnet-10.0.5.0/28 | subnet-092ced6aa04603165 | eu-central-1c | 10.0.5.0/28 |
| CLI_WIN | id-cli-win | eu-central-1c | 10.0.5.1/24 |
| CLI_LIN | id-cli-lin | eu-central-1c | 10.0.5.2/24 |
| SSH-SRV | i-09d3919ca6d27ab6b | eu-central-1 | 52.59.181.213 |
| NAT | i-09d3919ca6d27ab6b | eu-central-1 | 52.59.181.213 |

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
| Key pair | subnet-10.0.5.0/28 | KEY-I346-SUB-DEVOPSTEAM05 |
| Key pair | SSH-SRV | KEY-I346-DMZ-DEVOPSTEAM05 |

## Diagramme de l'infrastructure

![image](https://github.com/user-attachments/assets/ae877b19-68b1-4559-967b-753f9430a63e)




