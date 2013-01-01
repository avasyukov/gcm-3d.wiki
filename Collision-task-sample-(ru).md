Пример задачи с ударом шарика по преграде.

```xml
	<task snapTimeInterval="1E-7" snapNum="250" >
	<!-- Шаг между снапшотами - 0.1 мкс. Снапшотов 250. Итого считаем 25 мкс. -->

		<!-- Первое тело - преграда -->
		<body id="target">
			<!-- Нормировка размера сетки -->
			<size norm="0.001m" />
			<!-- Материал - сталь 09Г2С -->
			<material id="steel09G2S" />
			<!-- Учитываем пластику -->
			<rheology type="plasticMises" />
			<!-- Грузим сетку -->
			<mesh type="msh" file="layer-kur.msh" />
			<!-- Снапшоты пишем с полной расчётной сетки -->
			<snapvtu snap="body_%i_snap_%s.vtu" />
		</body>

		<!-- Второе тело - ударник -->
		<body id="striker">
			<!-- Нормировка размера сетки -->
			<size norm="0.001m" />
			<!-- Материал - сталь 20 -->
			<material id="steel20" />
			<!-- Учитываем пластику -->
			<rheology type="plasticMises" />
			<!-- Грузим сетку и делаем ей параллельный перенос -->
			<mesh type="msh" file="sphere.msh" />
			<transform type="translate" x="12" y="8" z="-3.5"/>
			<!-- Снапшоты пишем с полной расчётной сетки -->
			<snapvtu snap="body_%i_snap_%s.vtu" />
		</body>

		<!-- Материалы нам пока непонятны, так что параметры не в библиотеке материалов, а в теле таска -->
		<material id="steel09G2S" rho="7860kg/m3" la="200GPa" mu="78GPa" yieldLimit="200MPa" deformationLimit="0.05" />
		<material id="steel20" rho="7860kg/m3" la="200GPa" mu="78GPa" yieldLimit="750MPa" deformationLimit="0.75" />

		<!-- Исходное возмущение - у шарика есть скорость в заданном направлении -->
		<initial_state>
			<area type="box" minX="0" minY="0" minZ="-20" maxX="100" maxY="100" maxZ="0" />
			<values vx="566.4m/s" vy="566.4m/s" vz="462.5m/s" />
		</initial_state>

		<!-- На боковые поверхности преграды ставим условие неподвижной границы, чтобы закрепить ее в "рамке". -->

		<border>
			<calculator type="FixedBorderCalculator" />
			<area type="box" minX="-100" maxX="100" minY="-0.01" maxY="0.01" minZ="-10" maxZ="10" />
		</border>

		<border>
			<calculator type="FixedBorderCalculator" />
			<area type="box" minX="-100" maxX="100" minY="29.99" maxY="30.01" minZ="-10" maxZ="10" />
		</border>

		<border>
			<calculator type="FixedBorderCalculator" />
			<area type="box" minX="-0.01" maxX="0.01" minY="-100" maxY="100" minZ="-10" maxZ="10" />
		</border>

		<border>
			<calculator type="FixedBorderCalculator" />
			<area type="box" minX="29.99" maxX="30.01" minY="-100" maxY="100" minZ="-10" maxZ="10" />
		</border>

	</task>
```