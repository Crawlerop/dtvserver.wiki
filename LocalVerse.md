localVerse is a platform for exposing localCaster instances. It uses FRP for tunneling and requires a token.  
# How to use localVerse
1. Login to your localVerse account, if you don't have localVerse account, you need to register your localVerse account.
2. Once you've logged in to your localVerse account, click the user profile icon, then click "Your localCaster forward token" button
3. The token will be automatically copied to the clipboard, go to the folder where localCaster was located, open the config.json file, then paste the token to the "dtv_forward_key" option
# Features
localVerse is a volunteer-based platform to watch local programming. When the channel you're watching has local programming depending on your area, localVerse defaults to "Local Feed". localVerse's "National Feed" can still be watched by selecting an option. depending on the server you're watching, localVerse channels (including the "Local Feed") have watermark placed on the bottom left. the "National Feed" streams doesn't have the watermark, although not all of the national feeds streamed by other users decided to use that. Some "National Feed" streams may includes a little bit of local specific content, eg. in Indonesia, most channels have an adzan prayer in Jabodetabek area, and many streams, including MetroTV, tvOne from Youtube, 20 Detik, Vidio, and, most pay TV providers decided to include it, while some satellite feeds often replaces those prayers with advertisements, because those advertisements were meant to be replaced for "Local Feed" streams. So the adzan prayer for Jabodetabek area was intentional, therefore those prayers were replicated on localVerse.
# Why LocalVerse
Some countries required those broadcasters to give specific amount of airtime for local programming. For example, in Indonesia, [private broadcasters in Jakarta were required to give 10% of their airtime for the placement of local news, local programs, etc.](https://kpi.go.id/id/umum/38-dalam-negeri/36770-pemenuhan-10-siaran-konten-lokal-sebagai-sebuah-tanggungjawab-dan-kesadaran) Those rules don't apply to Video streaming in general, causing Jakartacentrism, a phenomenon where Jabodetabek is dominating against other areas in Indonesia. so localVerse aims to implement this feature. Also, some local channels have non-existent or broken live streaming links, which localVerse also aims to fix this problem.
# Coverage
in Indonesia, localVerse only hosts the channels from Jabodetabek (including National Feeds) by default. If supported, those feeds can be watched if you're living in Jabodetabek, or by selecting "National Feed" option if you're outside Jabodetabek. for those who live outside Jabodetabek, each person hosts the server necessary for streaming local content from private broadcasters.  

Some localVerse servers can be geo-restricted, which can be done by setting "dtv_geoblock" option (default: false) to true in config.json

# Local channels streaming sites before localVerse
Aereo: Streaming service to watch local channels. While it has a free version, this version has crippled functionality compared to the paid version.    
loCast: Streaming service to watch local channels. However, loCast is not as free as you might think of. While you could watch local channels without paying anything, at 15 minutes, the donation interruption sends you back to the TV Guide, therefore, the free version of loCast is more like a free trial rather than a free plan.  

Fortunately, all two of non-free local channel services were shut down due to a lawsuit against various television networks.