Errbit spread the error details among more tables due to this we run the following script in rails console to get more insights about some specific error message.

`result = []`

`Problem.where(message: "NoMethodError: undefined method 'native_app?' for nil:NilClass").flat_map(&:notices).flat_map(&:request).map{|f| result << [f['cgi-data']['HTTP_CASHPLAY_SDK'], f['cgi-data']['HTTP_X_REQUESTED_WITH']]};nil`

`result.uniq`

Above script return an array with info about SDK version and game name where the error raised.