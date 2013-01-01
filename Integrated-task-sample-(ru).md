Если нужно стартовать расчёт на сетке, полученной из внешней системы, делаем это так:

```xml
	<task snapTimeInterval="0.01" snapNum="10" >
	<!-- Пишем 10 снапшотов через 0.01 секунды каждый. Итого полное время счёта будет 0.1 секунды. -->

		<!-- Одно тело в расчёте -->
		<body id="casTestBody">
			<!-- Безразмерная единица в файле модели соответствует 0.1 метра. -->
			<size norm="0.1m" />
			<!-- Материал - сталь. -->
			<material id="steel" />
			<!-- Расчётной сетки у нас нет, задаём только "внешнюю", по ней будет построена расчётная. -->
			<syncmesh type="cas" file="cube.cas" casID="0" />
			<!-- Снапшоты пишем отдельно с полной расчётной сеткой (с полной информацией) 
				и отдельно с данными на внешней сетке (как результат увидит внешняя система). -->
			<snapvtu snap="body_%i_snap_%s.vtu" />
			<snapvtu snap="cas_body_%i_snap_%s.vtu" snapMeshType="cas" snapMesh="cube.cas" />
		</body>

		<!-- Параметры стали брать из этого файла. -->
		<material id="steel" file="matlib/steel.mat" />

		<!-- Начальных условий нет - воздействие задаётся гранусловием. -->

		<!-- Специфичный калькулятор границы. 
			Гранусловие в виде давления получается от внешней системы (на внешней сетке). -->
		<border>
			<calculator type="CasPressureCalculator" casID="0" pressureFileName="pressure.dat"/>
			<area type="box" minX="-100" maxX="100" minY="-100" maxY="100" minZ="-100" maxZ="100" />
		</border>

	</task>
```

Последующие шаги по времени в рамках того же расчёта устроены так:

```xml
	<task snapTimeInterval="0.01" snapNum="10" >

		<system>
			<timeline previousSnapNum="10" />
		</system>

		<body id="casTestBody">
			<size norm="0.1m" />
			<!-- Всё так же, только теперь грузим отдельно как внешнюю, так и расчётную сетки. -->
			<syncmesh type="cas" file="cube.cas" casID="0" />
			<mesh type="vtu" file="body_casTestBody_snap_10.vtu" />
			<snapvtu snap="body_%i_snap_%s.vtu" />
			<snapvtu snap="cas_body_%i_snap_%s.vtu" snapMeshType="cas" snapMesh="cube.cas" />
		</body>

		<border>
			<calculator type="CasPressureCalculator" casID="0" pressureFileName="pressure.dat"/>
			<area type="box" minX="-100" maxX="100" minY="-100" maxY="100" minZ="-100" maxZ="100" />
		</border>

	</task>
```