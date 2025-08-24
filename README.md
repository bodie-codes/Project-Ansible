# Ansible Web Server Deployment

Tento projekt slouží k automatickému nasazení a konfiguraci webového serveru (NGINX) na virtuálním stroji s Ubuntu 22.04 pomocí Ansible.

## Popis řešení

- **Prostředí:** Virtuální stroj s Ubuntu 22.04.
- **NGINX:** Nainstalován a nakonfigurován s vlastní konfigurací. Webové soubory jsou umístěny v `/opt/static-sites` a jsou vlastněny uživatelem `wwwwebapp`.
- **Uživatel:** Vytvořen dedikovaný uživatel `wwwwebapp` pro běh webové služby.
- **Firewall (UFW):** Nainstalován, povoleny porty 22 (SSH) a 80 (HTTP). Všechny ostatní příchozí porty jsou blokovány.
- **Zabezpečení:** Zakázáno přihlášení jako `root` přes SSH a povoleno pouze přihlášení pomocí SSH klíče.
- **Aktualizace:** Povolena automatická instalace bezpečnostních aktualizací.
- **Ochrana:** Nainstalován a spuštěn Fail2ban pro ochranu proti útokům hrubou silou.
- **Idempotence:** Playbooky jsou navrženy tak, aby při opakovaném spuštění neprováděly zbytečné změny, pokud je stav již správný.

## Jak spustit

1.  **Příprava:** Ujistěte se, že máte spuštěný virtuální stroj s Ubuntu a že na něj máte nastavený přístup přes SSH klíč.
2.  **Konfigurace:** V souboru `inventory/hosts.ini` nastavte správnou IP adresu vašeho virtuálního stroje.
3.  **Spuštění:** Z hlavního adresáře projektu spusťte playbook:
    ```bash
    ansible-playbook -i inventory/hosts.ini playbooks/site.yml
    ```
Po dokončení byste měli vidět výstup, který potvrdí, že všechny kroky byly úspěšně provedeny. Můžete ověřit funkčnost otevřením IP adresy ve webovém prohlížeči.