# How to create plugin for tools

* Create directory in "tools/js/fhq.tools" with prefix: "tools_" (Example: tools_example)
* Create index.js file (Example: "tools/js/fhq.tools/tools_example/index.js")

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

## How test your plugin

* Open in editor js file: "tools/js/fhq.tools.js"
* Add your tool to array window.fhq.tools like another plugins

## How it works on real system

* FHQ core will be loaded file "tools/js/fhq.tools.js" with descriptions, tools names, tools identificators and tools localizations to main context
* When user opened page with tools, FHQ core show list of available tools
* When user click on plugin in list, FHQ core try load plugin from fhq.tools/tools_*/index.js (use jquery/getScript)
* After load script call init function with argumenet $('.some_container')
