<b><h1>Pogodoview!</h1></b>
<h2>Struktura Weatherlib</h2>


Aplikacja oparta będzie na bibliotece Weatherlib, która to jest zbudowany z trzech różnych warstw: <br>

<b>Modelu danych</b><br>
<b>Dostawców pogody</b><br>
<b>Klientów Pogody</b><br>


Niezależnie który dostawca z pośród trzech zostanie wybrany dane będą zawsze wyświetlone w odpowiednim formacie
Obsługiwani są trzy dostawcy pogody:


<b>1. Openweathermap</b><br>
<b>2. Yahoo! Weather</b><br>
<b>3. WeatherUnderground</b></br>

<h2>Model class</h2>
![](http://imageshack.com/a/img913/7855/eXZuBF.png) <br>
<b>CurrentWeather</b> class trzyma dane o aktualnej pogodzie<br>
<b>WeatherHourForecast</b> trzyma dane o pogodzie w ciągu godziny <br>
<b>WeatherForecast</b> trzyma dane o pogodzie na przyszłe dni.<br>

Więcej informacji: "WeatherLib":http://survivingwithandroid.github.io/WeatherLib/


Informacje o aplikacji: "README":https://github.com/weatherapps/Pogodoview/blob/master/README.md





<b>Podział obowiązków:</b><br>
Damian Cichocki: połączenie z bazą danych i odebranie informacji<br>
Bartłomiej Cempa: widget na pulpit<br>
Daniel Gdański: menu oraz wygląd (material design)<br>
Piotr Rogowski: google maps + GPS, odebranie lokalizacji <br>