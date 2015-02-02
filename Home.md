Welcome to the fukuro wiki!

A few things you should know before installing:
* Installator is broken. For now you can install Tinyboard and then just copy Fukuro's files into installed Tinyboard folder (just save your ``inc/instance-config.php`` file). Don't worry, we will fix it ASAP.
* You will have to copy ``inc/instance-config.php.example`` to ``inc/instance-config.php``.
* Files from all boards are stored in ``cdn/`` folder. You have to make a subdomain ``cdn.boardname.com`` and then make a symbolic link from ``cdn.boardname.com`` to ``cdn/`` folder. In Linux, you can do this by running ``ln -s /webuser/cdn.boardname.com /webuser/boardname.com/cdn`` in your webserver's console.