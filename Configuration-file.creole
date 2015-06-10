Some options can be permanently configured in the configuration file.

= Managing your Videolibrary

Download destination can be configured by the config file {{{~/MyLibrary/Configs/mediathek.cfg}}} (in Property-List format) as follows:

{{{
{
         videolibrary = /home/user/Videos/Mediathek;
}
}}}

Using {{{mediathek-worker.pl --updatesearch 1 --destination somedir}}} on an existing search or adding {{{--destination somedir}}} to {{{--autfetch}}} puts downloaded files into that subfolder of the videolibrary.

= Output table formatting

Information for title searches and/or autofetch entries is present in tables. Information presented there can be configured in the configuration file like so:

{{{
{
	videolibrary = /home/user/Videos/Mediathek;
	itemTableFormatting = {
		parameters = { width = 90; };
		columns = {
			channel = { width = -7; format = "%*s"; };
			date = { width = 19; format = "%*s"; };
			title = { width = -50; format = "%*s"; };
			topic = { width = -20; format = "%*s"; };
		};
		print = (channel, date, title, topic);
	};
	searchTableFormatting = {
		parameters = { width = 90; };
		columns = {
			id = { width = 4; format = "%*s"; };
			expression = { width = -50; format = "%*s" };
			destination = { width = -20; format = "%*s" };
		};
		print = ( id, expression, destination );
	};
}
}}}
The above entry will also display the topic field (not done by default) for item search and expands to a wider table of 90 columns (79 default) for both item search and table of active searches.
