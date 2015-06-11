By default, Angelo will start on port 4567.

In a modular style app, the port number can be set as follows:


	require 'angelo'

	class WebServer < Angelo::Base

	  get '/' do
	    puts "You got me"
	  end

	end

	WebServer.run!('localhost', 4568)

