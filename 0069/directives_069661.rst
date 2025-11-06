.. file-id: 69661
.. generated: 2025-11-06T03:45:14.488236Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. figure:: /images/fig_23.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_30.png
    :align: center
    :width: 50%

    Sample caption.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_54.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 120px
.. figure:: /images/fig_41.png
    :align: left
    :width: 75%

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')

.. separator: 6

.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 75%
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 480px
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_36.png
    :align: center
    :width: 75%

    Test only.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 120px
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_81.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_59.png
    :align: right
    :width: 240px

    Demo figure.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_71.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
