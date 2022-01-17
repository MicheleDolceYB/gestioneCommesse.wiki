L'app utilizza docker e sfrutta sail (framework di laravel) per generare e gestire in automatico un container su docker.

- installare Laravel
- installare Composer
- installare Docker
- installare Php

Una volta installato l' occorrente va installato laravel Sail:
- composer require laravel/sail --dev
- php artisan sail:install


Per generare il container docker dal progetto laravel:

./vendor/bin/sail up

Solo che questo comando su windows non è direttamente eseguibile da shell quindi bisogna eseguirlo tramite ubuntu (che è stato installato insieme a wsc durante l'installazione di Docker)
- da cmd entrare nella shell di linux eseguendo il comando 'wsc' da cmd windows
- andare nel progetto laravel e rieseguire ./vendor/bin/sail up tramite linux

Una volta generato il container basta farlo partire dall'app di docker e connettere il db nel file .env al db del container.
