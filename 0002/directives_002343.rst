.. file-id: 2343
.. generated: 2025-11-06T03:45:01.427345Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: text

    console.log("hello")

.. separator: 2

.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. figure:: /images/fig_46.png
    :align: right
    :width: 240px

    Test only.
.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: json

    { "k": "v" }
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_48.png
    :align: left
    :width: 75%

    Test only.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 4

.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 240px
.. figure:: /images/fig_48.png
    :align: left
    :width: 480px

    Caption with *emphasis*.

.. separator: 2

.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_65.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }

.. separator: 4

.. figure:: /images/fig_63.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/fig_41.png
    :align: right
    :width: 50%

    Demo figure.
.. code-block:: text

    console.log("hello")
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. figure:: /images/fig_55.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. bad123::
    option1: value
