.. file-id: 46616
.. generated: 2025-11-06T03:45:09.515913Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. figure:: /images/fig_65.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: json

    { "k": "v" }
.. code-block:: yaml

    key: value
.. figure:: /images/fig_90.png
    :align: center
    :width: 240px

    Caption with *emphasis*.

.. separator: 5

.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. figure:: /images/fig_28.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 480px
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. figure:: /images/fig_34.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_25.png
    :align: left
    :width: 120px

    Test only.
.. figure:: /images/fig_76.png
    :align: center
    :width: 240px

    Test only.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 4

.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
