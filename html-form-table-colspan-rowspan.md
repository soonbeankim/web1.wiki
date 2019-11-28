
```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="#" method="get">
	
	이름:<input type="text" name="userName" ><br/>
	ID:<input type="text" name="userID" ><br/>
	PW:<input type="password" name="userPW" ><br/>
	Telno:<input type="password" name="Phone1" size="5" >-
			<input type="text" name="Phone2" size="5">-
			<input type="text" name="Phone2" size="5"><br/>
	Photo:<input type="file" name="picture"><br/>
	Gender:<input type="radio" name="gender" value="man" checked="checked">male
			<input type="radio" name="gender" value="woman ">female<br/>
	language:<input type="checkbox" name="language" value="kor" checked="checked">Korean
			<input type="checkbox" name="language" value="Eng">English
			<input type="checkbox" name="language" value="jap">Janpanese
			<input type="checkbox" name="language" value="chinese">Mandarin<br/>
	자기소개:<textarea rows="5" cols="20"></textarea><br/>
	nation:<select>
			<option>Kor</option>
			<option>USA</option>
			<option>Jap</option>
			<option>Chin</option>
	</select> <br/>
	favfood:<select multiple="multiple">
				<option>김치</option>
				<option>파전</option>
				<option>동동주</option>
				<option>빈대떡</option>
			
			</select>
	
	
	<br/>
	<br/>
	<input type="submit" name="okBtn" value ="OK">
	
	</form>
</body>
</html>

```