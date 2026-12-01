# Miniprojekti
Debian-palvelimen kovennus Ansiblella


**Projekti koventaa tyhjän Debian 13 -palvelimen yhdellä Ansible-komennolla: palomuuri, brute force -suoja ja automaattiset tietoturvapäivitykset.**

Lynisin tietoturvapisteet (Hardening index) nousivat tyhjällä koneella 63:sta 68:aan.

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/38d177e6-4931-4cea-9253-0e62415b0b48" />


<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/1f73259c-d357-4c1f-9054-4c5e01910168" />


## Käyttöönotto

Testattu tyhjällä Debian 13 koneella.

    sudo apt-get update
    sudo apt-get -y install git ansible
    git clone https://github.com/melmi4/miniprojekti.git
    cd miniprojekti
    ansible-playbook site.yml -K

Anna oma sudo-salasanasi, kun `BECOME password:` kysyy sitä.

## Mitä projekti tekee

| Rooli | Tehtävä |
|---|---|
| firewall | Asentaa ufw-palomuurin, sallii vain SSH:n (portti 22) ja estää muun sisään tulevan liikenteen |
| fail2ban | Estää tunniksi IP-osoitteen, josta tulee 5 väärää SSH-kirjautumista 10 minuutin sisällä |
| autoupdates | Asentaa tietoturvapäivitykset automaattisesti kerran päivässä |

Tila on idempotentti: uudelleenajo ei muuta mitään, jos kone on jo halutussa tilassa (`changed=0`).

## Testaus

    sudo ufw status verbose
    sudo fail2ban-client status sshd
    cat /etc/apt/apt.conf.d/20auto-upgrades
    sudo lynis audit system

## Rakenne

    ├── ansible.cfg
    ├── hosts.ini        # localhost, ajetaan paikallisesti ilman SSH:ta
    ├── site.yml
    └── roles/
        ├── firewall/
        ├── fail2ban/
        └── autoupdates/

Projekti ajetaan paikallisesti (`ansible_connection=local`), jotta sen voi ottaa käyttöön tyhjällä koneella ilman SSH-avaimia tai erillistä käyttäjätunnusta.

## Tekijä 

Mohamed Elmi
