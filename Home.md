<!DOCTYPE>
<html lang="ru">
    <head>
        <title><?php echo $about_me; ?></title>
    </head>
    <?php
		$name="Дмитрий";
		$age=24;
		$email="dimvilkester@gmail.com";
		$city="Кострома";
		$about_me="Системный администратор";
    ?>
    <body>
        <h1>Страница пользователя Дмитрий</h1>
        <dl>
            <dt>Имя</dt>
            <dd><?php echo $name; ?></dd>
        </dl>
        <dl>
            <dt>Возраст</dt>
            <dd><?php echo $age; ?></dd>
        </dl>
        <dl>
            <dt>Адрес электронной почты</dt>
            <dd><a href="mailto:dimvilkester@gmail.com"><?php echo $email; ?></a></dd>
        </dl>
        <dl>
            <dt>Город</dt>
            <dd><?php echo $city; ?></dd>
        </dl>
        <dl>
            <dt>О себе</dt>
            <dd><?php echo $about_me; ?></dd>
        </dl>
    </body>
</html>