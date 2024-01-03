# Creating NHL Goal Celebration Automation

In this guide, we will walk you through setting up a Home Assistant automation for celebrating NHL goals. This automation will trigger when your favorite NHL team scores a goal and can be customized to create an exciting experience in your home. 

## Automation Overview

Here is an overview of how the automation works:

- When a goal is scored, the Goalfeed component fires an event called 'goal', including event data that identifies which team scored.

- The automation is configured to trigger when this 'goal' event occurs, but it filters events to only react to goals scored by the specified NHL team.

- Various actions are performed when a goal event is triggered, such as playing an audio file, turning on lights, and initiating a light show.

## Setting Up the Automation

To set up the NHL goal celebration automation in Home Assistant, follow these steps:

1. Create an automation using the following YAML configuration:

```yaml
automation:
  - alias: 'NHL Goal Celebration'
    trigger:
      platform: event
      event_type: goal
    action:
      - delay: "00:00:{{ states.input_number.goalfeed.state | int }}"
      - service: homeassistant.turn_on
        entity_id: input_boolean.goaling
      - service: media_player.play_media
        data:
          entity_id: media_player.your_media_player
          media_content_id: https://your-home-assistant-url/local/audio/goalhorn.mp3
          media_content_type: audio/mp3
      - service: script.turn_on
        entity_id: script.goal_start
```

Replace the placeholders with your specific configuration details.

2. Add an `input_number` entity to your Home Assistant configuration to control the delay between the goal event and the celebration. Example:

```yaml
input_number:
  goalfeed:
    name: Goalfeed Delay
    initial: 30
    min: 0
    max: 180
    step: 1
```

This input_number allows you to adjust the delay time easily.

3. Create an input_boolean in your main configuration to represent the status of the goal celebration script. Example:

```yaml
input_boolean:
  goaling:
    name: Goal Celebration Active
    initial: off
```

This input_boolean will help control the automation's behavior.

4. Configure the media_player entity to play the goal horn audio on your desired media devices. Adjust the entity_id and media_content_id accordingly.

5. Implement additional actions or customize the automation as per your preferences. You can add more services to control lights, send notifications, or trigger other devices during the celebration.

6. To end the goal celebration automatically, create a second automation. Here's an example:

```yaml
automation:
  - alias: 'Turn off goal'
    trigger:
      platform: state
      entity_id: input_boolean.goaling
      to: 'on'
      for:
        seconds: 30
    action:
      - service: media_player.stop_media
        data:
          entity_id: media_player.your_media_player
      - service: script.turn_on
        entity_id: script.goal_stop
      - service: homeassistant.turn_off
        entity_id: input_boolean.goaling
```

This automation will deactivate the celebration after 30 seconds of activation.

## Light Sequence Scripts

The light sequence for the celebration is controlled through scripts. Below are the script configurations for the light sequence:

```yaml
goal_start:
  sequence:
    - service: scene.turn_on
      entity_id: scene.all_dark
    - service: script.turn_on
      entity_id: script.goal_repeat

goal_loop:
  sequence:
    - condition: state
      entity_id: input_boolean.goaling
      state: 'on'
    - alias: swon
      service: homeassistant.turn_on
      data:
        entity_id: light.goallight
        rgb_color: [255, 0, 0]
        brightness: 255
        transition: 0.25
    - delay:
        seconds: 0.25
    - condition: state
      entity_id: input_boolean.goaling
      state: 'on'
    - alias: swoff
      service: homeassistant.turn_off
      data:
        entity_id: light.goallight
        transition: 0.25
    - delay:
        seconds: 0.25
    - alias: loop
      service: script.turn_on
      data:
        entity_id: script.goal_repeat

goal_repeat:
  sequence:
    - condition: state
      entity_id: input_boolean.goaling
      state: 'on'
    - delay:
        seconds: 1.5
    - service: script.turn_on
      entity_id: script.goal_loop

goal_stop:
  sequence:
    - service: homeassistant.turn_off
      entity_id: script.goal_loop
    - service: homeassistant.turn_off
      entity_id: script.goal_repeat
    - service: homeassistant.turn_on
      entity_id: group.main_floor
    - service: light.turn_on
      entity_id: light.goallight
      data:
        brightness: 255
        rgb_color: [255, 172, 68]
```

These scripts control the light sequence during the celebration, allowing you to customize the visual effects according to your preferences.

With this automation and script setup, you can enjoy NHL goal celebrations in your Home Assistant setup and create an immersive experience when your favorite team scores a goal. Feel free to customize the configuration further based on your specific requirements.
