-----------------**Port Forwarding Via Iptables Oracle**--------------------------



> $ sudo iptables -L  

Then saved the rules to a file so I could add the relevant ones back later 

$ sudo iptables-save > ~/iptables-rules  

Then ran these rules to effectively disable iptables by allowing all traffic through:  

$ iptables -P INPUT ACCEPT  
$ iptables -P OUTPUT ACCEPT  
$ iptables -P FORWARD ACCEPT  
$ iptables -F  

To clear all iptables rules at once, run this command:  

$ iptables --flush



var copy = function(target) {
    var textArea = document.createElement('textarea')
    textArea.setAttribute('style','width:1px;border:0;opacity:0;')
    document.body.appendChild(textArea)
    textArea.value = target.innerHTML
    textArea.select()
    document.execCommand('copy')
    document.body.removeChild(textArea)
}

`var pres = document.querySelectorAll(".comment-body > pre")`
`pres.forEach(function(pre){`
  `var button = document.createElement("button")`
  `button.className = "btn btn-sm"`
  `button.innerHTML = "copy"`
  `pre.parentNode.insertBefore(button, pre)`
  `button.addEventListener('click', function(e){`
    `e.preventDefault()`
    `copy(pre.childNodes[0])`
  `})`
`})`