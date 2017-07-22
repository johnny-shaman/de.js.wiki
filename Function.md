## defined at Function.prototype

- function it () {}.keep  
function.prototype.constructor sets itselves  
and return it function (not return it.prototype)  
  
- function it () {}.__(PropertyDescriptors)  
Object.defineProperties(it.prototype, PropertyDescriptors)  
and return it.keep  
  
- function it () {}._(prototypeDefinition)  
Object.assign(it.prototype, prototypeDefinition)  
and return it.keep  
  
- function it () {}._(SuperFunction)  
it extends Super and return it.keep  
  
- function it () {}.fact(PublicStaticsObject)  
it.fact sets public static property  
and return it.keep