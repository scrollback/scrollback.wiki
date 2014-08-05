## Goals ##
* Support single-page apps which need to reinitialize Scrollback without reloading the page
* Provide APIs to interact with the Scrollback using parent page JS

## Embed ##
```html
<script>
(function(d,s,p,e,f){
  this.sb=f=function(){f.q.push(arguments)}; f.q=[];
  if(p!='https:')p='http:';
  d.write('<'+s+' src="'+p+'//scrollback.io/sb.js></'+s+'>');
}(document,'script',location.protocol));
</script>
<a class='sb-link'>Discussion powered by <span class='sb-logo'>Scrollback</span></a>
```