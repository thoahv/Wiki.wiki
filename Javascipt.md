## Datetime convert int to format datetime	
`var convertIntToString=function(val,format){
		var date=new Date(parseInt(val)*1000);
		var obj={
			yyyy : date.getFullYear(),
			yy : date.getFullYear().toString().substr(2),
			mm : date.getMonth().length ==2 ? date.getMonth() : '0' + date.getMonth().toString(),
			dd : date.getDay().length ==2 ? date.getDay() : '0' + date.getDay().toString(),
			h : date.getHours(),
			i : date.getMinutes(),
			s : date.getSeconds(),
			ms : date.getMilliseconds()
		};
                var str = '';
		if(format = "yyyy/mm/dd H:i")
		    str = obj['yyyy'] + '/' + obj['mm'] + '/' + obj['dd'] + ' ' + obj['h'] + ':' + obj['s'];
		return str;
	}`
## Input text validation number
`$('#counter__c').keypress(function(e) {
            var verified = (e.which == 8 || e.which == undefined || e.which == 0) ? null : String.fromCharCode(e.which).match(/[^0-9]/);
            if (verified) {e.preventDefault();}
    });`