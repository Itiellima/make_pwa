# make_pwa
Guia de criação PWA em projeto Laravel.

rode no terminal da raiz do projeto:
    composer require ladumor/laravel-pwa

depois:
    php artisan vendor:publish --provider="Ladumor\LaravelPwa\PWAServiceProvider"

inclua:

    no head:
        {{-- manifest pwa --}}
        <link rel="manifest" href="/manifest.json">


    no body:
        <script>
            if ("serviceWorker" in navigator) {
                navigator.serviceWorker.register("/service-worker.js");
            }
        </script>

copie e cole o restante dos itens na public do projeto.
