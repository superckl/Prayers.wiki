## Getting Started

Prayers contains a very simple API that allows you to modify nearly everything. To begin, Prayers listens to FML intermod communications with the key "register". This means that FML and will handle checking if Prayers is enabled for you! If it is, Prayers will respond to the communication you sent. Here is an example of sending a communication to Prayers:

    FMLInterModComms.sendMessage("Prayers", "register", "me.superckl.exampleaddon.integration.PrayersIntegration.register");

If Prayers is not enabled, this message will simply do nothing. However, if Prayers is running, it will receive the message after FML Initialization via the IMCEvent. When this happens, Prayers will parse the String you passed along with the message. In this example, the String points to the method "register" in the class "PrayersIntegration".


    package me.superckl.exampleaddon.integration;
    
    public class PrayersIntegration {
    
    	public void register(){
    		//Register Altar blocks, prayers, and recipes here.
    	}
    
    }
Of course, you can do whatever you wish inside the actual method. This is just an easy way of having FML and Prayers handle loaded-checking for you. We're now going to discuss a bit more advanced features of the system Prayers has implemented for this.

The above example is a very simple class and may not be suitable for more advanced integration setups. There are a few options that you can use to make this fit into your integration setup.

Firstly, we note that in the above example, a public constructor that takes no arguments is required. Prayers will instantiate an instance of PrayersIntegration so that it may invoke the method "register". If you do not want this, you can simple make "register" static:

    public class PrayersIntegration {
    
    	public static void register(){
    		//Register Altar blocks and recipes here.
    	}
    
    }

Prayers will no longer look for a blank constructor, and will simply invoke the method. Now, static methods may not fit into certain integration setups, so Prayers offer another way to accomplish this task.

In Prayers' utility package, there is an annotation named "InstanceField". As you may expect, this can be used to tell Prayers where to look for an instance. Say I have the following class:

    public class PrayersIntegration {
    
    	public static final PrayersIntegration INSTANCE = new PrayersIntegration();
    	
    	private PrayersIntegration() {}
    	
    	@InstanceField("INSTANCE")
    	public void register(){
    		//Register Altar blocks and recipes here.
    	}
    	
    }

In this example, if we sent the same intermod communication as before, Prayers will see that "register" is not a static method, and instead of instantiating a new instance of PrayersIntegration, it will look for a static field called "INSTANCE" in the current class that it can use as an instance. This allows you to have complete control over your instances and still have your setup be compatible with Prayers. (**Note that Prayers will complain if the field you specified in the annotation isn't valid.** You may also specify fully-qualified class names in the annotation if your instance is not contained in the same class.)

If none of the above works for you, you can of course go with the classic `Loader.isModLoaded("Prayers")` approach.

## Actually Doing Stuff

Now that we've gotten the formalities out of the way, it's time to actually do things. First, we look at registering new blocks for use in Altars.

### Altar Blocks

Take the following example straight from Prayers itself:

    AltarRegistry.registerBlock(Blocks.diamond_block, new SimpleAltarBlockInfoProvider(false, true, CalculationEffectType.NONE, CalculationEffectType.FIRST_ADDITION, 0F, 150F));

This method call is telling Prayers two things. First, that diamond blocks should be considered a valid Altar block. Second, that diamond blocks boost the max prayer points of an altar by 400 points. This example uses the [SimpleAltarBlockInfoProvider](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/SimpleAltarBlockInfoProvider.java), which is just that. It's a very simple implementation of [IAltarBlockInfoProvider](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/IAltarBlockInfoProvider.java). If you wish to implement your own info providers, you are welcome to do so. Block location and metadata is passed with every call to the info provider, allowing for very specific data to be returned.

[CalculationEffectType](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/utility/CalculationEffectType.java) has four possible values: NONE, FIRST_ADDITION, MULTIPLICATION, and SECOND_ADDITION. When an Altar's stats are calculated, this determines how the number returned by the info provider is factored in. The names are self explanatory. FIRST_ADDITIONs are added first, then multiplied by all MULTIPLICATIONs, then all SECOND_ADDITIONs are added.

### Offering Table Recipes

Here is another example from Prayers:

    final ItemStack filledBottle = ModFluids.filledHolyBottle();
    AltarRegistry.registerOfferingTableRecipe(new BasicTableCraftingHandler(filledBottle, new ItemStack(Items.potionitem, 1, 0), Collections.EMPTY_LIST, 200, 0.5F));

This method call is telling Prayers that there is a way to create holy water bottles on offering tables. Specifically, it says that one water bottle, no tertiary ingredients, and 200 ticks with a drain of 0.5 points/tick will create one holy water bottle. **Note that the offering table only holds stacks with one item as inputs. If you wish to require more than one of an item, add it more than once to the tertiary ingredients list. The end result of the recipe may be larger than one item.** This example uses the [BasicTableCraftingHandler](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/BasicTableCraftingHandler.java), a very simple implementation of [OfferingTableCraftingHandler](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/OfferingTableCraftingHandler.java). There is also an [NBT sensitive version](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/BasicTableNBTCraftingHandler.java). Feel free to implement your own crafting handlers if you need special conditions.

### Mobs That Use Prayers

If you wish to implement a LivingEntity that uses prayers and want to use Prayers' built in damage calculations, simply have your LivingEntity implement [IPrayerUser](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/IPrayerUser.java). An example is the [Undead Wizard Priest](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/entity/EntityUndeadWizardPriest.java):

    public class EntityUndeadWizardPriest extends EntityMob implements IPrayerUser, IRangedAttackMob

If the mob is to have prayer points, you must handle that yourself.

### Adding Prayers

In [EnumPrayers](https://github.com/superckl/Prayers/blob/master/src/main/java/me/superckl/prayers/common/prayer/EnumPrayers.java), you'll find a method called 'addPrayer'. This is simply a helper method to add an entry to the enumeration using Forge's [EnumHelper](https://github.com/MinecraftForge/MinecraftForge/blob/master/src/main/java/net/minecraftforge/common/util/EnumHelper.java()). Here is an example:

    EnumPrayers.addPrayer("TEST", "test", "Test", new ArrayList<String>(), 1F, true, false, new ResourceLocation("textures/items/fire.png"))
Of course, you should provide a nicer display name and description for the prayer.