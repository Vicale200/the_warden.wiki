# **SCULK SHRIEKER**

![](https://i.ibb.co/Rb3d1MX/2022-07-10-23-25-11.png)

## **DESCRIPTION**

This block is the causant of the Warden generation. It can only summons a Warden if a near sculk sensor is activated. It uses block entity functions. 

## **STATISTICS**

**Blast resistance:** 6.2      
**Break resistance:** 6.2      
**Harvest tool:** Hoe     
**XP:** 5                                    

## **STATES**

This block is a waterloggable block. It has some data values it uses for Warden generation like an int called timer and a boolean called generated.     

**TIMER:** It's used like a cooldown so if you spawn a Warden and the Warden goes too far, this block needs 60 seconds to generate another Warden.     
    
**GENERATED:** On this depends if the block can generated Wardens or not. If you use silk touch the sculk shrieker you place on survival can't generate Wardens but if you are in creative it will.         

## 1.16.5 GENERATION

    @Override
    public void tick(BlockState state, ServerWorld world, BlockPos pos, Random random) {
        super.tick(state, world, pos, random);
        this.blocked = false;
        int x = pos.getX();
        int y = pos.getY();
        int z = pos.getZ();
        List<? extends PlayerEntity> list = world.getEntitiesOfClass(PlayerEntity.class,
                state.getShape(world, pos).bounds().move(pos).inflate(20.0D));
        List<? extends Warden> list2 = world.getEntitiesOfClass(Warden.class,
                state.getShape(world, pos).bounds().move(pos).inflate(26.0D));
        if (list2 != null) {
            for (Warden ignored : list2) {
                this.blocked = true;
            }
        } else {
            this.blocked = false;
        }
        if (state.getValue(SculkShrieker.TIMER) > 0) {
            if (WardenAndSculkConfig.generate_warden.get()) {
                world.getBlockTicks().scheduleTick(new BlockPos(pos), state.getBlock(), 20);
                world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.TIMER, state.getValue(SculkShrieker.TIMER) - 1));
            }
        } else {
            world.getBlockTicks().scheduleTick(new BlockPos(pos), state.getBlock(), 1);
        }

        if (state.getValue(SculkShrieker.PHASE) != ShriekerPhases.ANGRY && state.getValue(SculkShrieker.TIMER) == 0 &&
                !this.blocked && world.getDifficulty() != Difficulty.PEACEFUL
                && !state.getValue(SculkShrieker.GENERATED) && WardenAndSculkConfig.generate_warden.get() && list != null) {

            for (int x2= -7;x2 <15;x2++){
                for (int y2= -7;y2 <15;y2++){
                    for(int z2= -7;z2 <15;z2++){
                        BlockPos nPos = new BlockPos(x+x2,y+y2,z+z2);
                        BlockState nState = world.getBlockState(nPos);
                        if (nState.getBlock() == ModBlocks.SCULK_SENSOR.get()) {
                            if (nState.getValue(BlockStateProperties.LIT) && state.getValue(SculkShrieker.TIMER)==0) {
                                this.applyParticles = true;
                                this.playSoundUsingPhase(state,world,pos);
                                switch (state.getValue(SculkShrieker.PHASE)) {
                                    case CHILL:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhases.LITTLE_MOVEMENT)
                                                .setValue(SculkShrieker.TIMER, 6));
                                                break;
                                    case LITTLE_MOVEMENT:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhases.NERVOUS)
                                                .setValue(SculkShrieker.TIMER, 6));
                                                break;
                                    case NERVOUS:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhases.ANGRY)
                                                .setValue(SculkShrieker.TIMER, 6));
                                                break;
                                }
                                break;
                            }
                        }
                    }
                }
            }
        } else if (state.getValue(SculkShrieker.PHASE) == ShriekerPhases.ANGRY && !state.getValue(SculkShrieker.GENERATED) && 
          state.getValue(SculkShrieker.TIMER) == 0 &&
                !this.blocked && world.getDifficulty() != Difficulty.PEACEFUL && list!=null) {
            this.generated = false;
            this.generateWarden(pos.getX(),pos.getY(),pos.getZ(),world,random);
            world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhases.CHILL).setValue(SculkShrieker.TIMER, 60));
        }
     }


## 1.18.2 GENERATION

     @Override
    public void tick(BlockState state, ServerLevel world, BlockPos pos, Random random) {
        super.tick(state, world, pos, random);
        this.blocked = false;
        int x = pos.getX();
        int y = pos.getY();
        int z = pos.getZ();
        List<? extends Player> list = world.getEntitiesOfClass(Player.class,
                state.getShape(world, pos).bounds().move(pos).inflate(20.0D));
        List<? extends Warden> list2 = world.getEntitiesOfClass(Warden.class,
                state.getShape(world, pos).bounds().move(pos).inflate(26.0D));
        if (list2 != null) {
            for (Warden ignored : list2) {
                this.blocked = true;
            }
        } else {
            this.blocked = false;
        }
        if (state.getValue(SculkShrieker.TIMER) > 0) {
            if (WardenAndSculkConfig.generate_warden.get()) {
                world.scheduleTick(new BlockPos(pos), state.getBlock(), 20);
                world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.TIMER, state.getValue(SculkShrieker.TIMER) - 1));
            }
        } else {
            world.scheduleTick(new BlockPos(pos), state.getBlock(), 1);
        }

        if (state.getValue(SculkShrieker.PHASE) != ShriekerPhase.ANGRY && state.getValue(SculkShrieker.TIMER) == 0 &&
                !this.blocked && world.getDifficulty() != Difficulty.PEACEFUL
                && !state.getValue(SculkShrieker.GENERATED) && WardenAndSculkConfig.generate_warden.get() && list != null) {

            for (int x2= -7;x2 <15;x2++){
                for (int y2= -7;y2 <15;y2++){
                    for(int z2= -7;z2 <15;z2++){
                        BlockPos nPos = new BlockPos(x+x2,y+y2,z+z2);
                        BlockState nState = world.getBlockState(nPos);
                        if (nState.getBlock() == Blocks.SCULK_SENSOR) {
                            if (nState.getValue(BlockStateProperties.SCULK_SENSOR_PHASE) == SculkSensorPhase.ACTIVE && 
                                state.getValue(SculkShrieker.TIMER)==0) {

                                this.applyParticles = true;
                                this.playSoundUsingPhase(state,world,pos);
                                switch (state.getValue(SculkShrieker.PHASE)) {
                                    case CHILL:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhase.LITTLE_MOVEMENT)
                                                .setValue(SculkShrieker.TIMER, 6));
                                        break;
                                    case LITTLE_MOVEMENT:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhase.NERVOUS)
                                                .setValue(SculkShrieker.TIMER, 6));
                                        break;
                                    case NERVOUS:
                                        world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhase.ANGRY)
                                                .setValue(SculkShrieker.TIMER, 6));
                                        break;
                                }
                                break;
                            }
                        }
                    }
                }
            }
        } else if (state.getValue(SculkShrieker.PHASE) == ShriekerPhase.ANGRY && !state.getValue(SculkShrieker.GENERATED) && 
                state.getValue(SculkShrieker.TIMER) == 0 &&
                !this.blocked && world.getDifficulty() != Difficulty.PEACEFUL && list!=null) {
            this.generated = false;
            this.generateWarden(pos.getX(),pos.getY(),pos.getZ(),world,random);
            world.setBlockAndUpdate(pos, state.setValue(SculkShrieker.PHASE, ShriekerPhase.CHILL).setValue(SculkShrieker.TIMER, 60));
        }
    }