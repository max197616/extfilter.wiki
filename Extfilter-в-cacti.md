## Статистика работы ExtFilter в Cacti.

### SNMPD
На сервере с ExtFilter необходимо добавить в настройки snmpd в следующие строки:

    extend  .1.3.6.1.3.1983.1.1 readers_stats /bin/cat /var/run/extfilter-stat/readers
    extend  .1.3.6.1.3.1983.1.2 workers_stats /bin/cat /var/run/extfilter-stat/workers

где /var/run/extfilter-stat/readers и /var/run/extfilter-stat/workers пути к файлам, созданным скриптом extfilter-cacti.

### CRONTAB

Добавить в crontab сторку следующего вида:

    */5 * * * * root /home/max/filter/scripts/extfilter-cacti

где /home/max/filter/scripts/extfilter-cacti путь к скрипту, создающему файлы для snmpd.

### Cacti

Установите шаблоны из contrib/exfilter_cacti.tar.gz в cacti. Шаблоны экспортированы из cacti версии 0.8.8h.<br>
После импорта темплейтов, проверьте, что в Data Input Methods:<br>
ExtFilter - Reader statistics<br>
ExtFilter - Workers statistics<br>
правильный путь до snmpget.
