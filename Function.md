## defined at Function.prototype

- function It () {}.keep  
function.prototype.constructor sets Itself  
and get It function (not return it.prototype)  
  
- function It () {}.__(PropertyDescriptors)  
Object.defineProperties(it.prototype, PropertyDescriptors)  
and return It.keep  
  
- function It () {}._(prototypeDefinition)  
Object.assign(It.prototype, prototypeDefinition)  
and return It.keep  
  
- function It () {}._(SuperFunction)  
It extends Super and return It.keep  
  
- function It () {}.fact(PublicStaticsObject)  
It.fact sets public static property  
and return It.keep  
  
- function It () {}.de  
getter and setter of It.prototype  