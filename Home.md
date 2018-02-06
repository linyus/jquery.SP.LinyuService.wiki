# Welcome to the jquery.SP.LinyuService wiki!
1. **The Javascript need 3 lists:**<br>
* List 1:<br>
CityList - Column:Title(For data list)<br>
* List 2:<br>
AreaList - Column:Title(For data list), CityName(Lookup Title from List 1, only for relationship)<br>
* List 3:<br>
Data List - Column:Title,City(Lookup Title from List 1),Area(Lookup Title from List 2)<br><br>
2. **You can reference the javascript library as below:**<br>
### &nbsp;&nbsp;&nbsp;&nbsp;Javascript Reference
    <sharepoint:scriptlink name="SP.js" runat="server" ondemand="true" localizable="False"></sharepoint:scriptlink>
    <script language="javascript" src="/_layouts/15/Jquery/jquery-1.7.1.js" type="text/javascript"></script>
    <script language="javascript" src="/_layouts/15/Jquery/jquery.SP.LinyuService.js" type="text/javascript"></script>
3. **And you can run the javascript function as below:**<br>
### &nbsp;&nbsp;&nbsp;&nbsp;Javascript
    <script type="text/javascript">
    $(document).ready(function() {
        SPCustomServiceGetSelect("City","Area","AreaList","CityName","Title");
    })
    </script>
4. **Result**

**![Result](https://images0.cnblogs.com/blog/256729/201406/272208422895925.jpg)**