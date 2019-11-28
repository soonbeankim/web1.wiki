```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<form action="#" method="get">
	<table>
		<tr>
			<td>이름:</td>
			<td><input type="text" name="userName" ></td>
		</tr>
		<tr>
			<td>ID:</td>
			<td><input type="text" name="userID" ></td>
		</tr>
		<tr>
			<td>PW:</td>
			<td><input type="password" name="userPW" ></td>
		</tr>
		<tr>
			<td>Telno:</td>
			<td><input type="text" name="Phone1" size="5" >-
				<input type="text" name="Phone2" size="5">-
				<input type="text" name="Phone2" size="5">
			</td>
		</tr>
		<tr>
			<td>Photo:</td>
			<td><input type="file" name="picture"></td>
		</tr>
		<tr>
			<td>Gender:</td>
			<td><input type="radio" name="gender" value="man" checked="checked">male
				<input type="radio" name="gender" value="woman ">female
			</td>
		</tr>
		<tr>
			<td>language:</td>
			<td><input type="checkbox" name="language" value="kor" checked="checked">Korean
				<input type="checkbox" name="language" value="Eng">English
				<input type="checkbox" name="language" value="jap">Janpanese
				<input type="checkbox" name="language" value="chinese">Mandarin
			</td>
		</tr>
		<tr>
			<td>Introduce</td>
			<td>
				<textarea rows="5" cols="20" >간단하게 입력하세요 </textarea>
			</td>
		</tr>
		<tr>
			<td>Nation</td>
			<td>
				<select>
			<option>Kor</option>
			<option>USA</option>
			<option>Jap</option>
			<option>Chin</option>
				</select>
			</td>
		</tr>
		<tr>
			<td>FavFood</td>
			<td>
					<select multiple="multiple">
				<option>김치</option>
				<option>파전</option>
				<option>동동주</option>
				<option>빈대떡</option>
			
					</select>
			</td>
		</tr>
		<tr>
			<td></td>
			<td rowspan="2"><input type="submit" name="okBtn" value ="OK" ></td>
<!또는 이방법도 있음!!!!>
<td colspan="2" align="center"><input type="submit" name="okBtn" value ="OK" ></td>
<!align이 td속성으로 들어와야함!!!!!>
		</tr>
		
	</table>
	
	<br/>
	<br/>
	
	
	

	</form>


</body>



</html>

```