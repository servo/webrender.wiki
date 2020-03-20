# Next steps from our WR Perf

* Improving Texture caching seems like the best bet for improving perf to unblock Intel Gen 7.5
** Nical has submitted: https://phabricator.services.mozilla.com/D67575
** Once that lands, Jrmuizel to re-measure perf and see how things stack up
** GW to see if he can repro the jerky scroll on YouTube homepage on his older hardware (https://bugzilla.mozilla.org/show_bug.cgi?id=1576637)
** Nical also to spin off individual bugs for low-hanging texture caching fruit