# Mechanome

<!-- 
- https://chatgpt.com/c/6b1b65ce-f1ec-83e8-8781-bf4f3780b9c0
- https://chatgpt.com/c/6b1b79a7-fc88-83e8-97b0-558e87136590
TODO: use with gpui shell for mechanome simulation software https://github.com/orhun/molerat
TODO: use for reservoir physics math https://github.com/google/anneal
CONSIDER: `Resanome` rename... hmm, mechanome is established term, do I really want to invent a new name? better decide soon...
TODO: adopt xml format for https://mujoco.readthedocs.io/en/stable/overview.html -like model format for computational reservoirs
TODO: read this: https://arxiv.org/abs/1102.1889 and this https://arxiv.org/abs/2205.08373 and check this out https://stately.ai and this too https://www.keymaerax.org/
^ quote from *this*:  "Scientists have a pressing need to organize their experiments, their data, their results, and their conclusions into a framework such that this work is reusable, transferable, and comparable with the work of other scientists. In this paper, we will discuss the “ontology log” or olog as a possibility for such a framework."
 -->


<!-- 
TODO: architect the mechanome model definition syntax (next comment)
https://mujoco.readthedocs.io/en/stable/overview.html
 -->
<!-- 


<mechanome model="example">
  <default>
    <geom rgba=".8 .6 .4 1"/>
  </default>

  <asset>
    <texture type="skybox" builtin="gradient" rgb1="1 1 1" rgb2=".6 .8 1" width="256" height="256"/>
  </asset>

  <worldbody>
    <light pos="0 1 1" dir="0 -1 -1" diffuse="1 1 1"/>
    <body pos="0 0 1">
      <joint type="ball"/>
      <geom type="capsule" size="0.06" fromto="0 0 0  0 0 -.4"/>
      <body pos="0 0 -0.4">
        <joint axis="0 1 0"/>
        <joint axis="1 0 0"/>
        <geom type="capsule" size="0.04" fromto="0 0 0  .3 0 0"/>
        <body pos=".3 0 0">
          <joint axis="0 1 0"/>
          <joint axis="0 0 1"/>
          <geom pos=".1 0 0" size="0.1 0.08 0.02" type="ellipsoid"/>
          <site name="end1" pos="0.2 0 0" size="0.01"/>
        </body>
      </body>
    </body>

    <body pos="0.3 0 0.1">
      <joint type="free"/>
      <geom size="0.07 0.1" type="cylinder"/>
      <site name="end2" pos="0 0 0.1" size="0.01"/>
    </body>
  </worldbody>

  <tendon>
    <spatial limited="true" range="0 0.6" width="0.005">
      <site site="end1"/>
      <site site="end2"/>
    </spatial>
  </tendon>
</mechanome> -->