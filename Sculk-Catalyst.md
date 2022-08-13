# **SCULK CATALYST**

## **DESCRIPTION**

This is the causant of the sculk propagation when an entity dies. The range is 14x14x14, very similar as the sculk sensor.       

## **STATISTICS**

**Blast resistance:** 3        
**Break resistance:** 5           
**Harvest tool:** Hoe        

## **HOW IT WORKS**

The block class it's used just for visual effects. On the mod there is an event called EntitiesSpreadSculkEvent that uses the LivingExperienceDropEvent and uses it for make the sculk propagation.        

## **CONFIG**

You can disable the sculk propagation using "Sculk Propagation":        
**Sculk Propagation/Default Value:** True
