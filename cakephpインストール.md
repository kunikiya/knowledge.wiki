# composerインストール
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
composer self-update

# php-initをインストール
yum install --enablerepo=remi php-intl


composer install
composer create-project --prefer-dist cakephp/app