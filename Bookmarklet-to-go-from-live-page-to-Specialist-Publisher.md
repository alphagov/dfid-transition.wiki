Drag [this link](javascript:(function() {
	var req, hosts;

	hosts = { 
		'www-origin.integration.publishing.service.gov.uk': 'specialist-publisher.integration.publishing.service.gov.uk',
		'www-origin.staging.publishing.service.gov.uk': 'specialist-publisher.staging.publishing.service.gov.uk',
		'www.dev.gov.uk': 'specialist-publisher.dev.gov.uk',
		'www.gov.uk': 'specialist-publisher.publishing.service.gov.uk',
		'gov.uk': 'specialist-publisher.publishing.service.gov.uk'
	};

	apiLocation = "/api/content" + window.document.location.pathname;

	req = new XMLHttpRequest();
	req.open("GET", apiLocation, false);
	req.send(null);
	content = JSON.parse(req.responseText);

	publisherLocation = 'https://' + hosts[window.location.hostname] + '/dfid-research-outputs/' + content.content_id;
	window.location = publisherLocation;
})();) to your bookmarks bar.