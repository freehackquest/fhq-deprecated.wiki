# How to create plugin for tools

* Create directory in "www/js/fhq.plugins" with prefix: "tools_" (Example: tools_example)
* Create index.js file (Example: "www/js/fhq.plugins/tools_example/index.js")

## index.js file example

	window.tools_example = new function() {
		this.prefix = 'tools_example';
		// init 
		this.init = function(e){
			var pfx = this.prefix;
			e.html('<center><h1>Title</h1><br>'
				+ 'Please enter text:<br>'
				+ '<textarea id="' + pfx + '_input_text">Example here</textarea><br><br>'
				+ '<div class="fhqbtn" id="' + pfx + '_btnencode">Example Encode</div>'
				+ '<div class="fhqbtn" id="' + pfx + '_btndecode">Example Decode</div><br><br>'
				+ 'Result:<br>'
				+ '<textarea readonly=true id="' + pfx + '_output_text">...</textarea><br><br><br>'
				+ '</center>');
				
			$('#' + pfx + '_btnencode').unbind('click').bind('click', function(){
				var input_text = $('#' + pfx + '_input_text').val();
				input_text = window.tools_example.example_encode(input_text);
				$('#' + pfx + '_output_text').val(input_text);
			});
			
			$('#' + pfx + '_btndecode').unbind('click').bind('click', function(){
				var input_text = $('#' + pfx + '_input_text').val();
				input_text = window.tools_example.example_decode(input_text);
				$('#' + pfx + '_output_text').val(input_text);
			});
		}
		
		// dispose
		this.dispose = function(){
			
		}

		this.example_encode = function( data ) {	// Encodes data with MIME base64
			var enc='';
			return enc;
		}
		
		this.example_decode = function( data ) {
			var enc='';
			return enc;
		}
	};

Test page:

[[develop_plugin_tools_01.png]]


## How test your plugin

* Open in editor html file: "docs/develop_plugin_tools.html"
* change line ```<script src="../www/js/fhq.plugins/tools_base64/index.js"></script>``` to ```<script src="../www/js/fhq.plugins/tools_example/index.js"></script>```
* change line ```window.tools_base64.init($('.toolinfo'));``` to ```window.tools_example.init($('.toolinfo'));```

[[develop_plugin_tools_02.png]]

## How it works on real system

* FHQ core will be loaded file "www/js/fhq.plugins/plugins.js" with descriptions, plugin names, plugin identificators and plugin localizations to main context
* When user opened page with tools, FHQ core show list of available plugins
* When user click on plugin in list, FHQ core try load plugin from fhq.plugins/tools_*/index.js (use jquery/getScript)
* After load script call init function with argumenet $('.some_container')
