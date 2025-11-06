.. file-id: 1909
.. generated: 2025-11-06T03:45:01.354810Z

Directive Stress Suite
======================

.. figure:: /images/fig_94.png
    :align: left
    :width: 120px

    Demo figure.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_19.png
    :align: center
    :width: 50%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. figure:: /images/fig_19.png
    :align: right
    :width: 50%

    Demo figure.
.. figure:: /images/fig_63.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. admonition:: Warning

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_26.png
    :align: right
    :width: 480px

    Test only.
.. figure:: /images/fig_42.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%
.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 480px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_59.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops
