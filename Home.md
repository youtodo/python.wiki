<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" type="text/css" href="./style.css">
    <title>MAIN</title>
</head>
<body>
    <div class="container">        
        <ul class="main-links">
            <li><a href="./comment/">Добавление комментариев</a></li>
            <li><a href="./stat/">Просмотр статистики</a></li>
            <li><a href="./view/">комментарии</a></li>        
            <li><a href="./cgi-bin/sqlite.py">GO</a></li>        
        </ul>
    </div>
    
</body>
</html>


body {
	margin: 0px;
	padding: 5vh 0 0 0 ;
	background-color: #ccc;
	text-align: center;
}
.container {
	background-color: #fff;
	display: inline-block;
	position: relative;
	border-radius: 10px;
	/*width: 800px*/
}
.form {
	padding: 2vh 5vh;
	width: 600px;
}
.form__title {
	color: #12469b
}
.form .inputs{
	padding: 5px;
	margin-bottom: 10px;
	width: 200px;
	display: inline-block;
}
.button {
	cursor: pointer;
}
.desc{
	color: #a3a3a3
}
/*.main-links {
	text-align: left;
}*/
.main-links {
	padding: 50px
}
.main-links li{
	list-style-type: none;	
	position: relative;
	display: inline-block;
	height: 60px
}
.main-links li a{
	position: relative;
	display: inline-block;
	padding: 10px;
	text-decoration: none;
	background-color: #12469b;
	color: #fff;
	border-radius:5px;
	cursor: pointer;
}


<!DOCTYPE HTML>
<html>
<head>
<meta charset="utf-8">
<title>Обработка данных форм</title>
<link rel="stylesheet" type="text/css" href="../style.css">
</head>
<body>
    <div class="container">        
        <form class="form" action="/cgi-bin/form.py">
            <h2 class="form__title">Добавление комментария</h2>

            <input class="inputs" type="text" name="last-name" required placeholder="фамилия"><br>
            <input class="inputs" type="text" name="name" required placeholder="имя"><br>
            <input class="inputs" type="text" name="patronymic" placeholder="отчество"><br>
            <select class="inputs"  name="region">
                <option disabled>Выберите регион</option>
                <option value="1">Краснодарский край</option>
                <option value="2">Ростовская область</option>
                <option value="3">Ставропольский край</option>
            </select><br>
            <input class="inputs" type="text" name="region" placeholder="регион"><br>
            <input class="inputs" type="text" name="city" placeholder="город"><br>
            <span class="desc">Пример: 9999999999</span><br>
            <input class="inputs" type="tel" name="phone" placeholder="контактный телефон" pattern="[0-9]{3}[0-9]{7}"><br>
            <input class="inputs" type="email" name="mail" placeholder="e-mail"><br>
            <textarea class="inputs" cols="20" rows="5" name="comment" required placeholder="комментарий"></textarea><br>
            <input class="inputs" class="button" type="submit" value="Добавить">
        </form>
    </div>
    <script type="text/javascript" src="./comon.js"></script>
</body>
</html>



