Welcome to the jquery.SP.LinyuService wiki!
<sharepoint:scriptlink name="SP.js" runat="server" ondemand="true" localizable="False"></sharepoint:scriptlink>
<script language="javascript" src="/_layouts/15/Jquery/jquery-1.7.1.js" type="text/javascript"></script>
<script language="javascript" src="/_layouts/15/Jquery/jquery.SP.LinyuService.js" type="text/javascript"></script>
<script type="text/javascript">
$(document).ready(function() {
//源父字段名，源子字段名，源列表列表，父字段名，子字段名
    SPCustomServiceGetSelect("City","Area","AreaList","CityName","Title");    
})
</script>
Reference Link
https://www.cnblogs.com/jianyus/p/3812758.html