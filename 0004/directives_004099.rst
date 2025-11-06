.. file-id: 4099
.. generated: 2025-11-06T03:45:01.710643Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 75%

.. separator: 5

.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 1

.. figure:: /images/fig_61.png
    :align: left
    :width: 240px

    Demo figure.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 75%
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_87.png
    :align: right
    :width: 240px

    Demo figure.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_46.png
    :align: center
    :width: 480px

    Performance case.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 75%
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 240px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_49.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.

.. separator: 2

.. code-block:: python

    print('hello')
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 75%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 6

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. code-block:: python
print('no indent under code-block')
