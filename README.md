<mxfile host="app.diagrams.net" modified="2026-05-24T00:00:00.000Z" agent="5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/112.0.5615.49 Safari/537.36" etag="123456789" version="16.6.6" type="device">
  <diagram id="123456789" name="Page-1">
    <mxGraphModel dx="827" dy="585" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="585" background="#ffffff" math="0">
      <root>
        <!-- Актёры -->
        <mxCell id="1" value="Игрок" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#99ccff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="50" y="50" width="80" height="40" as="geometry"/>
        </mxCell>
        <mxCell id="2" value="Система" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#99ccff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="700" y="50" width="80" height="40" as="geometry"/>
        </mxCell>

        <!-- Основные use case -->
        <mxCell id="3" value="Проходить уровень" style="swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="50" y="120" width="200" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="4" value="Выполнять квест" style="swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="350" y="120" width="200" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="5" value="Собирать предметы и управлять инвентарём" style="swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="650" y="120" width="240" height="80" as="geometry"/>
        </mxCell>

        <!-- Вспомогательные use case -->
        <mxCell id="6" value="Сохранять/загружать игру" style="ellipse;whiteSpace=wrap;html=1;fillColor=#ffff99;strokeColor=#ffcc00;" vertex="1" parent="1">
          <mxGeometry x="50" y="350" width="140" height="40" as="geometry"/>
        </mxCell>
        <mxCell id="7" value="Обновлять информацию о квесте и бафах" style="ellipse;whiteSpace=wrap;html=1;fillColor=#ffff99;strokeColor=#ffcc00;" vertex="1" parent="1">
          <mxGeometry x="350" y="350" width="240" height="40" as="geometry"/>
        </mxCell>

        <!-- Мини-игры и специальные механики -->
        <mxCell id="8" value="Играть в мини-игру: сопоставление слов (папка)" style="swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="50" y="470" width="240" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="9" value="Играть в мини-игру: составление слов из букв (отдельно)" style="swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex="1" parent="1">
          <mxGeometry x="350" y="470" width=240 height=80 as=geometry/>
        </mxCell>
        <mxCell id="10" value=Использовать специальные механики (жертвоприношение, рандом, сундук, обменник)" style=swimlane;swimlaneFillColor=#e6f2ff;childLayout=stackLayout;horizontal=1;startSize=26;fillColor=#e6f2ff;strokeColor=#3366cc;" vertex=1 parent=1">
          <mxGeometry x=650 y=470 width=240 height=80 as=geometry/>
        </mxCell>

        <!-- Связи -->
        <mxCell id="11" value="" style="" edge="1" parent="1">
          <mxGeometry relative="1">
            <mxPoint as="sourcePoint"/>
            <mxPoint as="targetPoint"/>
            <array as="points">
              <mxPoint x=130 y=175/>
              <mxPoint x=350 y=175/>
            </array>
          </mxGeometry>
          <mxCell style=edgeStyle;" edge=1>
            <mxGeometry relative=1 as=geometry>
              <array as=points>
                <mxPoint x=350 y=375/>
                <mxPoint x=350 y=475/>
              </array>
            </geometry>
          </cell>
          <cell id=edgeStyle+include+arrow;" target=7 source=4 style=endArrow=classic;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=475 y=395/>
              <point x=475 y=475/>
            </geometry>
          </cell>
          <cell id=id+edgeStyle+include+arrow+" target=id+edgeStyle source=id+edgeStyle+include+arrow+" style=endArrow=classic;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=x+edgeStyle+include+arrow+" y=y+edgeStyle+include+arrow+" />
              <point x=x+edgeStyle source+include+" y=y+edgeStyle source+include+" />
            </geometry>
          </cell>
          <cell id=id+edgeStyle source+include+" target=id+edgeStyle source+" style=endArrow=classic;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=x+edgeStyle source+" y=y+edgeStyle source+" />
              <point x=x+edgeStyle source target+" y=y+edgeStyle source target+" />
            </geometry>
          </cell>
          <cell id=id+edgeStyle source target+" target=id+edgeStyle source target include+" style=endArrow=classic;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=x+edgeStyle source target include+" y=y+edgeStyle source target include+" />
              <point x=x+edgeStyle source target+" y=y+edgeStyle source target+" />
            </geometry>
          </cell>
          <cell id=id+edgeStyle source target include+" target=id+edgeStyle source target include extend+" style=endArrow=closed;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=x+edgeStyle source target include extend+" y=y+edgeStyle source target include extend+" />
              <point x=x+edgeStyle source target include+" y=y+edgeStyle source target include+" />
            </geometry>
          </cell>
          <cell id=id+edgeStyle source target include extend+" target=id+edgeStyle source target extend+" style=endArrow=closed;" edge=1>
            <geometry relative=1 as=geometry>
              <point x=x+edgeStyle source target extend+" y=y+edgeStyle source target extend+" />
              <point x=x+edgeStyle source target include extend+" y=y+edgeStyle source target include extend+" />
            </geometry>
          </cell>
      </root>
    </model>
  </diagram>
</file>
