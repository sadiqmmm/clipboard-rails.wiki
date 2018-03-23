Quick note for anyone trying to use this gem with Rails 5.1, including the current workaround/hacks to make it compatible with Turbolinks 5, your javascript requires should look similar to this to have all JS functionality required:

`//= require jquery`

`//= require twitter/bootstrap`

`//= require rails-ujs`

`//= require jquery.turbolinks`

`//= require turbolinks`

`//= require turbolinks-compatibility`

`//= require clipboard`

`//= require_tree .`