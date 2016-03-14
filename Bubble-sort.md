| adjective      |         noun        |        verb         |       what              | where                | How  |
|----------------|---------------------|---------------------|-------------------------|----------------------|------|
| outer          | loop                | starts              |                         | at the end of the array   |      |
| outer          | loop                | starts              |                         | at the first element of the array   |      |
| inner          |                     | move towards        |                         | at the beginning of the |   |
|                |                     | moving through      |                         | the list           |        |
|                |                     | comparing           |          adjacent values|                   |         |
|                |                     | swapping            |                         |                   |         |
|                |       values        | floats              |                         |                   |like a bubble |
|                | an specific value   | moves from          |   the beginning         | to the middle of the list | 
|                |                     |                     | just past the middle of | to the beginning |

<div id="tree">jhhhhhhhhh</div>

<script src="//cdnjs.cloudflare.com/ajax/libs/d3/3.4.11/d3.min.js"></script>
<script>
var data =  {
 "name": "flare",
 "children": [
  {
   "name": "analytics",
   "children": [
    {
     "name": "cluster",
     "children": [
      {"name": "AgglomerativeCluster", "size": 3938},
      {"name": "CommunityStructure", "size": 3812},
      {"name": "MergeEdge", "size": 743}
     ]
    },
    {
     "name": "graph",
     "children": [
      {"name": "BetweennessCentrality", "size": 3534},
      {"name": "LinkDistance", "size": 5731}
     ]
    }
   ]
  }
 ]
};

var radius = window.innerHeight;
var chart = d3.select('#tree').append('svg')
  .attr({
    width: window.innerWidth,
    height: window.innerHeight,
  })
  .append('g').attr({
    transform: 'translate(' + [70, 320] + ')rotate(60)',
  });

var tree = d3.layout.tree().size([60, radius/1.5]);

var nodes = tree.nodes(data);
var links = tree.links(nodes);

var diagonal = d3.svg.diagonal.radial()
  .projection(function(d) {
    return [d.y, d.x / 180 * Math.PI];
  });

chart.selectAll('path.link').data(links)
  .enter()
  .append('path')
  .attr({
    d: diagonal,
    fill: 'none',
    stroke: '#ccc',
    'stroke-width': 1
  });
var nodeContainer = chart.selectAll('g.node').data(nodes)
  .enter()
  .append('g')
  .attr({
    'class': 'node',
    transform: function(d) {
      return 'rotate(' + (d.x - 90) + ')translate(' + (d.y ) + ')';
    }
  });
nodeContainer.append('circle')
  .attr({
    fill: '#fff',
    stroke: '#78B446',
    'stroke-width': 4,
    r: 4
  });
nodeContainer.append('text')
  .attr({
    dx: -10,
    dy: -10
  }) 
  .text(function(d) {return d.name;})
</script>