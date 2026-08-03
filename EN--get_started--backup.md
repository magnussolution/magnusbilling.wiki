# Backup

It`s always a good idea to have a backup.

The standard backup intentionally excludes data from several large historical
tables. This keeps routine backups manageable, but it also means that a standard
backup is not a complete migration backup.

> **WARNING:**
> Do not use only the Backup menu or the `Backup` console command when
> migrating from MagnusBilling 7 to MagnusBilling 8. Follow the
> database dump if historical CDR data must be preserved.

#### Manual Backup

The project already has a script to do backups of the Databank and Asterisk files.
In the installation is already added an script in the Linux crontab to perform one backup per day. Default is set to 02:00 am.

#### Manually

Execute this command in SHELL of your server..
php /var/www/html/mbilling/cron.php Backup

#### Crontab

Setting up crontab -e

```text
```

 crontab -e

Search the line below and change the time as you see fit, or only comment in the line with ; to not make automated backups.

```text
```

 0 2 * * * php /var/www/html/mbilling/cron.php Backup

#### Backup Menu

It`s possible to view, download and delete backups via the Backup menu as well. The menu is located in the settings.

---

[Documentation home](Home) · [Documentation index](EN--index) · [Edit this page](https://github.com/magnussolution/magnusbilling8/edit/source/wiki/en/get_started/backup.rst)
