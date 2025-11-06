.. file-id: 24579
.. generated: 2025-11-06T03:45:05.412653Z

Directive Stress Suite
======================

.. figure:: /images/fig_13.png
    :align: left
    :width: 120px

    Sample caption.

.. separator: 4

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_82.png
    :align: center
    :width: 120px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 50%
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_75.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_75.png
    :align: left
    :width: 240px

    Test only.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: yaml

    key: value

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: yaml

    key: value
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 480px
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. figure:: /images/fig_13.png
    :align: left
    :width: 50%

    Demo figure.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 5

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: example
    :align: center
